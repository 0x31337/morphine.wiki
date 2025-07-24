# 🗂️ File Operations

Morphine provides robust, cross-platform file manipulation utilities in the `Morphine\\Base\\Services\\Files\\FileOperations` class. These methods allow you to create, rename, delete, copy, move, and upsert files and directories in a secure and consistent way, regardless of the host operating system.

> **For file upload and download, see:** [File Upload & Download](./File-Upload-Download.md)

---

## 📦 Where Are File Operations?
- **File:** `Base/Services/Files/FileOperations.php`
- **Namespace:** `Morphine\\Base\\Services\\Files`
- **Class:** `FileOperations`
- **All methods are static and PSR-12/camelCase**

---

## 📝 Major Methods in FileOperations

### `create(string $path, string $contents = '')`
Creates a new file with the given contents. Fails if the file already exists.
- **Returns:** `true` on success, or error code string (e.g. `'FILE_EXISTS'`, `'CANNOT_CREATE_DIR'`, `'WRITE_FAILED'`)

#### Example
```php
use Morphine\Base\Services\Files\FileOperations;

$res = FileOperations::create('/tmp/myfile.txt', 'Hello!');
if ($res === true) {
    // File created
} else {
    // Handle error
}
```

---

### `rename(string $oldPath, string $newPath)`
Renames a file or directory.
- **Returns:** `true` on success, or error code string (e.g. `'SOURCE_NOT_FOUND'`, `'CANNOT_CREATE_DIR'`, `'RENAME_FAILED'`)

#### Example
```php
FileOperations::rename('/tmp/old.txt', '/tmp/new.txt');
```

---

### `delete(string $path)`
Deletes a file or directory (recursively if directory).
- **Returns:** `true` on success, or error code string (e.g. `'NOT_FOUND'`, `'DELETE_FAILED'`, `'DELETE_DIR_FAILED'`)

#### Example
```php
FileOperations::delete('/tmp/myfile.txt');
FileOperations::delete('/tmp/mydir'); // Recursively deletes directory
```

---

### `copy(string $source, string $dest)`
Copies a file or directory (recursively if directory).
- **Returns:** `true` on success, or error code string (e.g. `'SOURCE_NOT_FOUND'`, `'CANNOT_CREATE_DIR'`, `'COPY_FAILED'`)

#### Example
```php
FileOperations::copy('/tmp/a.txt', '/tmp/b.txt');
FileOperations::copy('/tmp/dirA', '/tmp/dirB');
```

---

### `move(string $source, string $dest)`
Moves a file or directory (recursively if directory).
- **Returns:** `true` on success, or error code string

#### Example
```php
FileOperations::move('/tmp/a.txt', '/tmp/b.txt');
FileOperations::move('/tmp/dirA', '/tmp/dirB');
```

---

### `upsert(string $path, string $contents)`
Updates a file if it exists, otherwise creates it.
- **Returns:** `true` on success, or error code string (e.g. `'CANNOT_CREATE_DIR'`, `'WRITE_FAILED'`)

#### Example
```php
FileOperations::upsert('/tmp/myfile.txt', 'New contents');
```

---

## 🧑‍💻 Best Practices
- Always check the return value for errors.
- Use absolute paths or paths relative to your project root.
- Handle errors gracefully in your application logic.
- For file upload/download, use `FileService` (see [File Upload & Download](./File-Upload-Download.md)).

--- 