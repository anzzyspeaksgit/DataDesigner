# Plan: Extend ManagedBlobStorage for Custom DuckDB Connection and Cache Control

## Context

Client applications implementing `ManagedBlobStorage` currently have no way to:
1. Supply a custom DuckDB connection (needed to register custom fsspec clients for remote storage)
2. Opt out of local dataset caching (needed when relying on fsspec for remote reads)

Today, `load_managed_dataset_repository` always caches for any non-`LocalBlobStorageProvider` implementation (via `isinstance` check), and `DuckDBDatasetRepository` always creates its own DuckDB connection. These are both hard-coded behaviors that the caller cannot override.

## Approach

Add two optional hook methods to the `ManagedBlobStorage` protocol:
- `use_cache: bool` property (default `True` — preserves current behavior for existing impls)
- `create_duckdb_connection() -> duckdb.DuckDBPyConnection | None` method (default `None` — preserves current behavior)

Update `LocalBlobStorageProvider` to override `use_cache = False` (replacing the current `isinstance` check).

Update `DuckDBDatasetRepository` to accept an optional pre-built connection, and update `load_managed_dataset_repository` to delegate both behaviors to the blob storage instance.

## Critical Files

- `packages/data-designer-engine/src/data_designer/engine/resources/managed_storage.py`
- `packages/data-designer-engine/src/data_designer/engine/resources/managed_dataset_repository.py`

## Changes

### `managed_storage.py`

1. Add `TYPE_CHECKING` block to import `duckdb.DuckDBPyConnection` for typing only (already uses lazy imports at runtime).

2. Add to `ManagedBlobStorage` (non-abstract, generic defaults):
   ```python
   @property
   def use_cache(self) -> bool:
       """Whether to cache datasets locally before querying. Defaults to True."""
       return True

   def create_duckdb_connection(self) -> duckdb.DuckDBPyConnection | None:
       """Return a specific DuckDB connection to use, or None to create a default connection."""
       return None
   ```

3. Add to `ManagedBlobStorage` (abstract — path conventions are implementation-specific):
   ```python
   @abstractmethod
   def uri_for_dataset(self, locale: str) -> str:
       """Returns the URI for DuckDB to read the dataset for the given locale directly (no caching)."""
       ...

   @abstractmethod
   @contextmanager
   def get_dataset_blob(self, locale: str) -> Iterator[IO]:
       """Returns a file-like object for reading the dataset for the given locale (used for caching)."""
       ...
   ```

4. Add to `LocalBlobStorageProvider` (concrete implementations encoding the local path convention):
   ```python
   use_cache = False

   def uri_for_dataset(self, locale: str) -> str:
       return self._key_uri_builder(f"datasets/{locale}.parquet")

   @contextmanager
   def get_dataset_blob(self, locale: str) -> Iterator[IO]:
       with self.get_blob(f"datasets/{locale}.parquet") as fd:
           yield fd
   ```

### `managed_dataset_repository.py`

1. In `DuckDBDatasetRepository.__init__`, add parameter:
   ```python
   duckdb_conn: duckdb.DuckDBPyConnection | None = None,
   ```
   Use the provided connection if not `None`, otherwise create one:
   ```python
   self.db = duckdb_conn if duckdb_conn is not None else lazy.duckdb.connect(config=self._config)
   ```

2. Update `_register_datasets` to use `table.name` (the locale, e.g. `"en"`) instead of constructing the path from `datasets_root`:
   - Cache branch: `self._blob_storage.get_dataset_blob(table.name)`
   - No-cache branch: `self._blob_storage.uri_for_dataset(table.name)`
   - Remove all uses of `self._data_sets_root`

3. Remove the `datasets_root` parameter from `DuckDBDatasetRepository.__init__` (no longer needed externally; path logic lives in `ManagedBlobStorage`). Remove `DATASETS_ROOT` constant and `self._data_sets_root` field.

4. In `load_managed_dataset_repository`, replace:
   ```python
   use_cache=not isinstance(blob_storage, LocalBlobStorageProvider),
   ```
   With:
   ```python
   use_cache=blob_storage.use_cache,
   duckdb_conn=blob_storage.create_duckdb_connection(),
   ```

5. Remove the now-unused `LocalBlobStorageProvider` import.

## Usage Pattern for Client Implementors

```python
class MyRemoteBlobStorage(ManagedBlobStorage):
    use_cache = False

    def create_duckdb_connection(self) -> duckdb.DuckDBPyConnection:
        conn = duckdb.connect()
        conn.register_filesystem(my_fsspec_filesystem)
        return conn

    def uri_for_dataset(self, locale: str) -> str:
        # locale is just "en", "fr", etc. — implementation decides path/format
        return f"s3://my-bucket/data/{locale}"

    def _key_uri_builder(self, key: str) -> str:
        return f"s3://my-bucket/{key}"

    @contextmanager
    def get_blob(self, blob_key: str) -> Iterator[IO]:
        ...
```

The locale-only contract means the remote implementation never sees `"datasets/"` prefix or `.parquet` suffix — it just receives `"en"` and decides what that means.

## Verification

- Existing tests should pass unchanged (defaults preserve current behavior).
- Add/update tests in `tests/engine/resources/` to verify:
  - A custom `ManagedBlobStorage` with `use_cache = False` causes `DuckDBDatasetRepository` to skip caching
  - A custom `ManagedBlobStorage` with `create_duckdb_connection()` returning a connection causes that connection to be used as `self.db`
  - `LocalBlobStorageProvider.use_cache` is `False`
- Run `make check-all && make test`
