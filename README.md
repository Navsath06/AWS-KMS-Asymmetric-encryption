# AWS KMS – Asymmetric Encryption

## Project Overview
This project demonstrates asymmetric encryption using AWS Key Management Service (KMS). An asymmetric key pair is used to encrypt and decrypt a sample text file securely.

## AWS Services & Tools
- AWS KMS
- Amazon EC2
- AWS IAM
- Linux
- PuTTY

## Implementation
1. Created an asymmetric key in AWS KMS.
2. Configured an IAM role with the required KMS permissions.
3. Attached the IAM role to an EC2 instance.
4. Retrieved the public key from AWS KMS.
5. Created a sample file (`secret.txt`).
6. Encrypted the file using the public key.
7. Decrypted the encrypted data using AWS KMS.
8. Verified the original data after decryption.

## Architecture
[Click here to view architecture](Screenshots/KMS architecture.png)

## Project Outcome
Successfully implemented asymmetric encryption and decryption using AWS KMS, gaining practical experience in key management, IAM permissions, and data security.Lets see the outcome 

## Documentation
 [Click here to view the AWS KMS Project Report (PDF)](Secure File Encryption and Decryption using AWS KMS.pdf) for detailed implementation steps.

## Projects screenshots
### 1. Encrypt file
[Click here to view Encrypt screenshot](Screenshots/encryption.png)
### 2. Decrypt file
[Click here to view Decrypt screenshot](Screenshots/decryption.png)
