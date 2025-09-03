# AWS KMS Encryption Project (S3 Integration)

This project demonstrates how to use **AWS Key Management Service (KMS)** to secure data stored in Amazon S3. The goal is to understand how encryption works in the cloud, how KMS integrates with AWS services, and how access controls combine to enforce security.  

---

## What I Built
- Created a **Customer Managed Key (CMK)** in AWS KMS.  
- Set up an **S3 bucket** with default encryption using the CMK.  
- Uploaded and verified test files encrypted with the CMK.  
- Adjusted IAM and KMS key policies to control access and test different scenarios.  

---

## Why This Matters
Encryption provides a critical security layer in cloud environments. Even if attackers gain access to data, it remains unreadable without the proper key.  

Using AWS KMS provides:  
- Centralized key management  
- Fine-grained access control (IAM + KMS permissions)  
- Seamless integration with services like S3, EBS, and RDS  

---

## Step-by-Step Documentation
Each stage of the project is documented with explanations:  

1. [Create Customer Managed Key](./docs/01-create-key.md)  
2. [Create S3 Bucket With Default Encryption](./docs/02-s3-bucket-encryption.md)  
3. [Upload and Verify Encrypted Files](./docs/03-upload-verify.md)  
4. [IAM & KMS Permissions Testing](./docs/04-permissions-testing.md)  

---

## Key Learnings
- KMS requires both IAM and key policy permissions to function correctly.  
- Encryption can be transparent: once enabled, AWS handles it automatically during file uploads/downloads.  
- Security is strongest when layered—data access requires both S3 permissions and KMS rights.  

---

## Future Improvements
- Extend encryption to **EBS volumes** and **RDS databases**.  
- Enable **automatic key rotation** for long-term security.  
- Monitor key usage through **CloudTrail logs**.  

---

## Skills Demonstrated
- AWS KMS key management  
- S3 encryption with CMKs  
- IAM and KMS access control integration  
- Cloud security design and documentation  
