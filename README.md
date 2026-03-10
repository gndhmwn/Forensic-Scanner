# ForensicScan (forensic-scan)

A forensic file analysis and integrity monitoring tool for detecting anomalous files such as webshells, gambling content, or injected files in web server directories.

## Features

- **Directory Traversal**: Scan single files, wildcards (`/var/www/html/uploads/*`), or entire directories recursively
- **MAC Times Analysis**: Extract and display file metadata timestamps (creation, modification, access)
- **Ownership Check**: Detect files owned by web service users (www-data, nginx, apache, etc.)
- **SHA-256 Hashing**: Calculate file hashes using chunked reading (memory-safe for large files)
- **Shannon Entropy**: Detect obfuscated or encrypted files (threshold: 5.5)
- **Webshell Pattern Detection**: Identify common webshell patterns (base64_decode, eval, system, exec, etc.)
- **Gambling Keywords Detection**: Detect gambling/casino content (Indonesian & English)
- **Dangerous Script Detection**: Detect malicious JavaScript, phishing, keyloggers, etc.

## Usage

```bash
# Run
./analyzer_go /path/to/scan

# With filters
./analyzer_go /path --php --js --html
```

## License

For educational and security monitoring purposes only.

## Author

Senior Security Engineer (Blue Team)
