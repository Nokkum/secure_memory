<h1 align="center"> Changelog </h1>

# Unreleased
- **Release**: on Unix, dropping a buffer no longer calls `munlock` and `madvise(MADV_DODUMP)` before `munmap`. Unmapping already removes the lock and the dump exclusion, so this saves two system calls per buffer. Windows still unlocks before `VirtualFree`. See [Design Decisions](docs/design-decisions.md), decision 18.
- **Views**: `with_buffer()` and `view()` create the memoryview with `PyMemoryView_FromObject` directly instead of importing `builtins` and calling `memoryview` on every use. Behaviour is unchanged.
- **Zeroization**: a zero-length `write()` no longer moves the high-water mark, so `write(n, b"")` cannot make a later `clear()` or drop touch `n` bytes that were never written.
- **Tests**: added `test_empty_write_leaves_dirty_untouched` and `test_empty_write_is_bounds_checked_and_changes_nothing`.

# v0.3.2
- **Zeroization**: `clear()` and drop wipe only the bytes that were written, tracked by a high-water mark, instead of every byte. A large buffer that was never filled is no longer committed to memory just to be wiped. See [Memory Protection](docs/memory-protection.md).
- **Buffer protocol**: the exported pointer is the allocation's own pointer rather than one derived from a shared slice, and a failed `__getbuffer__` leaves `view->obj` NULL as CPython expects.
- **`require_lock=True`**: on Unix the `OSError` carries the OS `errno`.
- **Internals**: `PageBuf` no longer implements `DerefMut`, so `write()` is the only path that can make bytes non-zero.
- **Tests**: `test_require_lock_agrees_with_is_locked` no longer depends on what other tests have locked; added tests for the high-water mark and the `errno`.

# v0.3.1
- **Allocation**: Allocated straight from the OS with `mmap`/`VirtualAlloc`, committed lazily.
- **`require_lock=True`**: `require_lock=True` with `size == 0` raises `ValueError`, because an empty buffer cannot be locked.
- **`write()`**: accepts any byte buffer (`bytearray`, a `memoryview` of bytes, `array('B')`), not just `bytes`; other item formats such as `array('i')` are rejected, so a secret can be stored from a buffer the caller then overwrites.
- **`len(sm)`**: Objects stay truthy even when empty (`__bool__`).
- **Docs**: added documentation

# v0.3.0
- **Allocation**: every buffer now sits on whole pages of its own instead of in a `Vec`. `mlock`/`munlock` work per page and do not nest, so dropping one buffer could unlock pages another buffer (or unrelated heap data) shared with it, while `is_locked()` still said `True`. The length you ask for is unchanged. Each buffer now uses at least one page of `RLIMIT_MEMLOCK` (or the Windows working-set quota).
- **`SecureMemory(size)`**: an impossible or failed allocation raises `MemoryError` instead of aborting the process.
- **`require_lock=True`** (keyword-only): raises `OSError` instead of silently returning an unlocked buffer. The default is still best effort, so existing callers are unaffected.
- **Core dumps**: on Linux and Android the pages are marked `MADV_DONTDUMP` while the buffer lives. macOS and Windows have no equivalent applied.
- **`write()`**: accepts any bytes-like object (`bytearray`, `memoryview`, ...), not just `bytes`, so a secret can be stored from a buffer the caller then overwrites.
- **`len(sm)`** now works (`__len__`); `len()` is kept.
- **Borrow handling**: `with_buffer()` and `view()` use `try_borrow`, like `__getbuffer__`, so a concurrent borrow is a `BufferError`, never a panic.
- **Packaging**: added type stubs (`secure_memory.pyi`), a pytest suite. Removed the unused `tempfile` dev-dependency and zeroize's `derive` feature.

# v0.2.2
- bumped version to update description on PyPI.

# v0.2.1
- bumped version to update description on PyPI.

# v0.2.0
- **`write()`**: it now raises `BufferError` while any view is alive, including a slice or copy of a memoryview that was kept. Before, a consumer that releases the GIL could read mid-write and see a torn mix of old and new bytes. The check is race-free because PyO3's borrow flag already keeps `write()` apart from `read()` and from new views.
- **`__getbuffer__`**: it uses `try_borrow`, so a view requested while the object is being modified gives a `BufferError` instead of a panic.
- **Tests and docs**: there are three new tests (write refused with a live view, write refused with a retained derived view, `clear()` still working with a live view).
- Deliberately left `clear()` unguarded. A wipe that can be blocked would leave a leaked view's secret impossible to erase, since that view also keeps `Drop` from running. The cost is that a reader racing a `clear()` can see a partially wiped buffer, but never new plaintext.