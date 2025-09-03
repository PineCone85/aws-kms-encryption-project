# Step 1 – Create a Customer Managed Key (CMK) in AWS KMS

In this step, I created a **Customer Managed Key (CMK)** to use for encrypting data in Amazon S3. Unlike AWS-managed keys, CMKs give you full control over access permissions, rotation policies, and auditing.  

---

## Steps Taken

1. **Navigate to AWS KMS**
   - Open the AWS Management Console.  
   - Go to **Key Management Service (KMS)**.  
   - Select **Customer Managed Keys** and click **Create key**.  

2. **Configure Key Type**
   - Chose **Symmetric** key (used for both encryption and decryption).  
   - Kept key usage as **Encrypt and Decrypt**.  

3. **Define Key Details**
   - Gave the key a descriptive alias: `project-kms-s3-key`.  
   - Added a description: *"CMK for encrypting S3 data in security learning project"*.  

4. **Set Key Administrators**
   - Selected my IAM user as the key administrator.  
   - Administrators can manage the key but not necessarily use it for encryption.  

5. **Define Key Users**
   - Selected my IAM user as a key user.  
   - Key users are allowed to encrypt and decrypt data with the key.  

6. **Review & Create**
   - Reviewed all settings.  
   - Clicked **Finish** to create the CMK.  

---

## Why This Matters
Creating a CMK gives me **fine-grained control** over encryption. Unlike default AWS-managed keys, I can:
- Control **who can use** the key.  
- Control **who can manage** the key.  
- Audit all usage in **CloudTrail**.  
- Reuse the same key across services like S3, EBS, and RDS.  

---

## Next Step
With the key created, the next step is to create an **S3 bucket** and enable **default encryption** with this CMK.  
