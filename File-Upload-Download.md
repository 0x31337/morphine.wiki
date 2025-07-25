# 📁 File Upload & Download

> **Note:** As of Morphine vNEXT, all file upload and download logic has moved to `Morphine\\Base\\Services\\Files\\FileService`. If you previously used `Utils::secureUpload` or `Utils::secureDownload`, update your code to use `FileService::secureUpload` and `FileService::secureDownload` instead.

> **For file creation, renaming, deleting, copying, moving, and upsert, see:** [File Operations](./File-Operations.md)

---

## Secure File Uploads: `FileService::secureUpload`

### `FileService::secureUpload($directory, $mode, $types, $fileInput, $maxSize)`

A highly secure, PSR-12-compliant file upload utility.

- **$directory**: Target directory (from project root, e.g. `/uploads`)
- **$mode**: `'explicit'` (flat) or `'dat-based'` (date-based subfolders, like WordPress)
- **$types**: Array of allowed extensions (e.g. `['jpg','png']`) or `'*'` for all
- **$fileInput**: The `$_FILES['input']` array
- **$maxSize**: Max file size (e.g. `'20MB'`, `'1024KB'`, `'2GB'`, `'500B'`)

#### Returns
- On success: `[ 'SUCCESS', $publicPath ]` (relative path to uploaded file)
- On failure: An error code string in CAPS (e.g. `'FILE_TOO_LARGE'`, `'EXTENSION_NOT_ALLOWED'`, `'DANGEROUS_DOUBLE_EXTENSION'`)

#### Security Features
- Validates and sanitizes all inputs
- Prevents directory traversal, double extensions, and all common upload attacks
- Allows whitelisted multi-extensions (e.g. `.tar.gz`)
- Checks actual file size on disk (not just `$_FILES['size']`)
- Generates unique, safe filenames
- Sets strict file permissions (0640)
- Only allows uploads inside the project root

#### Example Usage in a Surface
```php
// In Application/config/channels.php
'use_upload_surface' => [
    'accepted_methods' => ['POST'],
    'access_control' => ['logged_in'],
    'parameters' => [
        'required' => [
            // ... your required params ...
        ]
    ],
    'operation' => 'Files\\FileService::secureUpload'
]
```

#### Example Usage in a User Operation
```php
use Morphine\Base\Services\Files\FileService;

class MyUploader {
    public static function uploadFile(array $reqData) {
        $result = FileService::secureUpload(
            '/uploads',
            'dat-based',
            ['jpg', 'png', 'tar.gz'],
            $_FILES['myfile'],
            '20MB'
        );
        if (is_array($result) && $result[0] === 'SUCCESS') {
            // Success logic
        } else {
            // Error handling
        }
    }
}
```

---

## Secure File Downloads: `FileService::secureDownload`

### `FileService::secureDownload($directory, $filename, $allowedTypes, $downloadName = null)`

A highly secure, PSR-12-compliant file download utility.

- **$directory**: Allowed base directory (e.g., '/uploads')
- **$filename**: The file to download (relative to $directory)
- **$allowedTypes**: Array of allowed extensions (e.g. `['pdf','jpg','zip']`)
- **$downloadName**: (Optional) Name to present to the user for download

#### Security Features
- Only allows downloads from directories listed in the `.env` variable `DOWNLOAD_ALLOWED_DIRS` (comma-separated, e.g. `/uploads,/public_files`)
- Sanitizes and validates the filename (no `..`, no null bytes, no absolute paths)
- Ensures the resolved file is inside an allowed directory
- Only allows whitelisted extensions (passed as `$allowedTypes`)
- Blocks dangerous extensions (php, env, htaccess, etc.)
- Sets correct headers for download
- Never leaks file paths or sensitive info on error
- (Optional) Log download attempts for audit

#### Example Usage in a Surface
```php
// In Application/config/channels.php
'download' => [
    'file' => [
        'accepted_methods' => ['GET', 'POST'],
        'access_control' => ['logged_in'],
        'parameters' => [
            'required' => [
                'string:' => ['filename'],
            ],
            'optional' => [
                'string:' => ['download_name'],
            ]
        ],
        'operation' => 'Files\\FileService::secureDownload'
    ]
],
```

#### Example Usage in a User Operation
```php
use Morphine\Base\Services\Files\FileService;

class MyDownloader {
    public static function downloadFile(array $reqData) {
        FileService::secureDownload(
            '/uploads',
            $reqData['filename'],
            ['pdf', 'jpg', 'zip'],
            $reqData['download_name'] ?? null
        );
        // This will exit after sending the file or error
    }
}
```

#### .env Configuration
Add a line to your `.env` file:
```
DOWNLOAD_ALLOWED_DIRS=/uploads,/public_files
```

#### Best Practices
- Always validate user permissions before allowing downloads.
- Use a restrictive whitelist for file types and directories.
- Never allow user input to control the full file path.
- Log download attempts for sensitive files if needed.

---

## 4️⃣ Best Practices & Security

- Always validate user permissions before allowing uploads or downloads (use `access_control` in surfaces).
- Use a restrictive whitelist for file types and directories.
- Never allow user input to control the full file path.
- Log download attempts for sensitive files if needed.
- Store uploads outside the web root if you do not want them to be directly accessible.
- Never trust the original filename or extension—`secureUpload` will sanitize and randomize it.

---

## 5️⃣ Error Codes

Both methods return clear error codes for all failure cases:
- `'FILE_TOO_LARGE'`
- `'EXTENSION_NOT_ALLOWED'`
- `'DANGEROUS_DOUBLE_EXTENSION'`
- `'FORBIDDEN_DIRECTORY'`
- `'EXTENSION_NOT_ALLOWED'`
- ...and more

Always check the return value and handle errors gracefully in your app.

---

## 6️⃣ Advanced: Image Compression

You can also use `Utils::compressImage` to create thumbnails or optimize images:
```php
$result = Utils::compressImage(
    '/uploads/original.jpg',
    '/uploads/thumb.jpg',
    150, 150, 80
);
if ($result === true) {
    // Thumbnail created
} else {
    // Handle error
}
```

---

## 7️⃣ File Service & File Operations Exception Codes (What to Handle in Surfaces)

File upload, download, and file operations may return specific exception codes as strings. You should handle these in your surface's `exception` array to provide user-friendly error messages or redirects.

### 📁 FileService::secureUpload Exception Codes
| Code                        | Description                                                      |
|-----------------------------|------------------------------------------------------------------|
| `ROOT_NOT_FOUND`            | Project root directory could not be resolved                     |
| `UPLOAD_DIR_NOT_FOUND`      | Target upload directory does not exist and could not be created   |
| `INVALID_UPLOAD_PATH`       | Target upload path is outside the project root                   |
| `INVALID_FILE_INPUT`        | Invalid or missing file input                                    |
| `FILE_TOO_LARGE`            | File exceeds allowed size                                        |
| `UPLOAD_INCOMPLETE`         | File upload was incomplete                                      |
| `NO_FILE_UPLOADED`          | No file was uploaded                                             |
| `NO_TMP_DIR`                | Temporary upload directory missing                               |
| `CANT_WRITE`                | Cannot write to disk                                             |
| `UPLOAD_EXTENSION_BLOCKED`  | PHP extension blocked the upload                                 |
| `UPLOAD_ERROR`              | General upload error                                             |
| `INVALID_TMP_FILE`          | Temporary file is invalid                                        |
| `INVALID_MAX_SIZE`          | Max size parameter is invalid                                    |
| `INVALID_FILENAME`          | Filename is invalid                                              |
| `NO_EXTENSION`              | File has no extension                                            |
| `DANGEROUS_DOUBLE_EXTENSION`| File has a dangerous double extension                            |
| `EXTENSION_NOT_ALLOWED`     | File extension is not allowed                                    |
| `CANNOT_CREATE_DATE_DIR`    | Could not create date-based subdirectory                         |
| `INVALID_FINAL_PATH`        | Final destination path is invalid                                |
| `MOVE_FAILED`               | Could not move uploaded file                                     |

### 📁 FileService::secureDownload Exception Codes
| Code                        | Description                                                      |
|-----------------------------|------------------------------------------------------------------|
| `DOWNLOAD_NOT_ALLOWED`      | Downloading is not allowed (env/config)                          |
| `DOWNLOAD_DIR_NOT_ALLOWED`  | Directory is not in allowed list                                  |
| `INVALID_FILENAME`          | Filename is invalid                                              |
| `FILE_NOT_FOUND`            | File does not exist or is not readable                           |
| `FORBIDDEN_DIRECTORY`       | Attempt to download from forbidden directory (root/Base)          |
| `EXTENSION_NOT_ALLOWED`     | File extension is not allowed                                    |

#### Notes:
- Any of these codes can be mapped in your surface's `exception` array to a view or redirect.
- You may also define your own codes in custom file logic.

**For FileOperations error codes, see:** [File Operations](./File-Operations.md)

**Example surface config:**
```php
'upload_file' => [
    'accepted_methods' => ['POST'],
    'operation' => 'Files\\FileService::secureUpload',
    'exception' => [
        'FILE_TOO_LARGE' => 'upload_error',
        'EXTENSION_NOT_ALLOWED' => 'upload_error',
        'DANGEROUS_DOUBLE_EXTENSION' => 'upload_error',
        'INVALID_FILE_INPUT' => 'exception',
    ],
    'display' => 'upload',
]
```

---

## 📚 See Also
- [Security Practices](./13.-Security.md)
- [Framework Utils](./17.-Framework-Utils.md)
- [Routing and Events](./03.-Routing-and-Events.md)

--- 