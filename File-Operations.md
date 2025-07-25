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

## 6️⃣ Security: Industrial-Grade File Operations

Morphine's FileOperations are designed for maximum security and safety. All file operations are protected by the following measures:

- **Allowed Directories Only:**
  - All file operations are restricted to directories you specify in `Application/config/files.php` (e.g., `/uploads`, `/public_files`).
  - Any attempt to access or modify files outside these directories is blocked with a `NOT_ALLOWED` error.

- **Path Sanitization & Validation:**
  - All paths are checked for directory traversal (`..`), null bytes, and forbidden characters.
  - Absolute path escapes and symlink attacks are blocked.
  - Any unsafe path returns a `FORBIDDEN_PATH` error.

- **Symlink Protection:**
  - Operations on symlinks are forbidden and return `FORBIDDEN_SYMLINK`.

- **File Type & Permission Checks:**
  - Only regular files and directories are allowed.
  - All created files are set to strict permissions (`0640`).
  - All writes use `LOCK_EX` to prevent race conditions.

- **No Privilege Escalation:**
  - All operations are performed as the web server user.
  - No operation can escape the project root or allowed directories.

- **Best Practices:**
  - Always keep your allowed directories minimal and specific.
  - Never allow user input to control the full file path without validation.
  - Log sensitive operations if needed for audit.
  - Handle all error codes in your surface's `exception` array for user feedback.

**Example `Application/config/files.php`:**
```php
return [
    'ALLOWED_DIRS' => [
        '/uploads',
        '/public_files',
    ],
];
```

---

## 7️⃣ FileOperations Exception Codes (What to Handle in Surfaces)

File operations may return specific exception codes as strings. You should handle these in your surface's `exception` array to provide user-friendly error messages or redirects.

| Code                        | Description                                                      | Applies To                |
|-----------------------------|------------------------------------------------------------------|---------------------------|
| `FILE_EXISTS`               | File already exists                                              | create                    |
| `CANNOT_CREATE_DIR`         | Could not create directory                                       | create, rename, copy, upsert|
| `WRITE_FAILED`              | Could not write file contents                                    | create, upsert            |
| `SOURCE_NOT_FOUND`          | Source file/directory not found                                  | rename, copy, move        |
| `RENAME_FAILED`             | Could not rename file/directory                                  | rename                    |
| `NOT_FOUND`                 | File/directory not found                                         | delete                    |
| `DELETE_FAILED`             | Could not delete file                                            | delete                    |
| `READ_DIR_FAILED`           | Could not read directory contents                                | delete, copy              |
| `DELETE_DIR_FAILED`         | Could not delete directory                                       | delete                    |
| `COPY_FAILED`               | Could not copy file                                              | copy                      |
| `UNKNOWN_TYPE`              | Path is not a file or directory                                  | delete, copy              |

#### Notes:
- Any of these codes can be mapped in your surface's `exception` array to a view or redirect.
- You may also define your own codes in custom file logic.

**Example surface config:**
```php
'file_create' => [
    'accepted_methods' => ['POST'],
    'operation' => 'Files\\FileOperations::create',
    'exception' => [
        'FILE_EXISTS' => 'file_error',
        'CANNOT_CREATE_DIR' => 'file_error',
        'WRITE_FAILED' => 'file_error',
    ],
    'display' => 'fileops',
]
```

--- 