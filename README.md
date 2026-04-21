# PDF Digital Signature Tool

A secure, self-contained, browser-based PDF digital signature application using the RSA-PSS algorithm.

## Features

- **Client-Side Security:** All cryptographic operations (key generation, signing, verifying) happen entirely in your browser. No files or keys are ever uploaded to a server.
- **RSA-PSS:** Uses the robust RSA-PSS (2048-bit) algorithm for signing.
- **Key Management:** Generate new key pairs or import existing Public/Private keys in JWK format.
- **Sign PDF:** Drag and drop a PDF file, sign it using your private key, and download the resulting `.sig` signature file.
- **Verify PDF:** Verify the authenticity of a document by checking the original PDF and the `.sig` file against the signer's public key.
- **Dark/Light Theme:** Fully responsive UI with a built-in dark and light mode toggle.
- **Portable & Serverless:** A single `index.html` file containing everything. No external dependencies or build steps required.


https://github.com/user-attachments/assets/a9d8498a-2e97-4e3e-9a74-9f30b8fa66a4

## How to Use

### 1. Key Management (Setup)
1. Open `index.html` in your web browser.
2. Go to the "1. Key Management" tab.
3. Click "Generate New Key Pair" to create your cryptographic identity.
4. Save your **Private Key (.key)** securely. You need this to sign documents.
5. Share your **Public Key (.pub)** with anyone who needs to verify your signatures.

### 2. Sign Document (Creator)
1. Go to the "2. Sign Document" tab.
2. Drag and drop a PDF file or click to browse.
3. Click "Sign Document" (this uses your loaded private key).
4. Download the resulting `.sig` file.
5. Send both the PDF and the `.sig` file to the recipient.

### 3. Verify Signature (Recipient)
1. Go to the "3. Verify Signature" tab.
2. Load the original PDF.
3. Load the `.sig` file.
4. Load the signer's Public Key (`.pub`).
5. Click "Verify Signature". The tool will indicate whether the signature is valid and the document is authentic.


## Technologies Used

- HTML5
- CSS3 (Vanilla)

- JavaScript (Web Crypto API)

## License

MIT License
