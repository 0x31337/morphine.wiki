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

## 📚 See Also
- [Security Practices](./13.-Security.md)
- [Framework Utils](./17.-Framework-Utils.md)
- [Routing and Events](./03.-Routing-and-Events.md)

--- 