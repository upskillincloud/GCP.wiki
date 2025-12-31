<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# NOW SAME TERRAFORM I WANT TO EXECUTE BUT USE GOOGLE AUTH LOGIN ISTEAD OF KEYS I NEED STEPS BOTH AT MY LAPTOP AND ON GCP

To run the same Terraform but use **Google login instead of the JSON key**, switch to Application Default Credentials (ADC) with `gcloud`.[^1][^2]

## 1. Changes on your laptop

1. **Install gcloud CLI** (if not already)
    - Download and install from: https://cloud.google.com/sdk.[^1]
2. **Login and set ADC**

```bash
gcloud auth login                       # login as upskillincloud@...
gcloud auth application-default login   # sets ADC for tools like Terraform
```

    - This opens a browser, you sign in, and it writes
`~/.config/gcloud/application_default_credentials.json`.[^2][^3]
3. **Update Terraform provider**

In `provider.tf`, remove `credentials`:

```hcl
terraform {
  required_providers {
    google = {
      source  = "hashicorp/google"
      version = "~> 6.0"
    }
  }
}

provider "google" {
  project = "hub-network-prj-480502"
  region  = "us-east1"
  zone    = "us-east1-b"
  # no credentials here – Terraform will use ADC from gcloud
}
```

4. **Ensure key-based env vars are not overriding ADC**

In the same terminal where you run Terraform:

```bash
unset GOOGLE_APPLICATION_CREDENTIALS
unset GOOGLE_CLOUD_KEYFILE_JSON
```

5. **Run Terraform**

```bash
cd /c/terraform/gcp_tf
terraform init
terraform plan
terraform apply
```

Terraform’s Google provider will automatically pick up the ADC file from gcloud and call APIs as your user account.[^4][^2]

## 2. Required setup on GCP side

Because Terraform will act **as your user**, that user must have the same roles you were granting to the service account:

- At **Organization** level (`sha-infotech.com`):
    - `Folder Creator` or `Folder Admin` (for `google_folder`)
    - `Project Creator` if you also create projects
- At the **tooling project** level (`hub-network-prj-480502` or similar):
    - At least `Editor` (or more restricted custom roles) so Terraform can read/modify resources in that project.

You already have strong org‑level roles on your user (Organization Admin, Project Creator, etc.), so folder creation with ADC should work once Terraform stops using the JSON key.[^5][^6]

If the next run still fails, share just the new error message; it will confirm which principal (user vs SA) is being used.
<span style="display:none">[^10][^11][^12][^13][^14][^15][^16][^17][^18][^19][^20][^21][^22][^23][^24][^25][^26][^27][^28][^29][^30][^31][^32][^33][^34][^35][^7][^8][^9]</span>

<div align="center">⁂</div>

[^1]: https://docs.cloud.google.com/docs/terraform/authentication

[^2]: https://dev.to/jajera/best-practice-set-up-gcloud-auth-and-application-default-credentials-adc-3dhk

[^3]: https://docs.cloud.google.com/docs/authentication/application-default-credentials

[^4]: https://registry.terraform.io/providers/hashicorp/google/latest/docs/guides/provider_reference

[^5]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/images/82718604/32286fbb-a642-4955-8338-2d7524a00cdc/image.jpg

[^6]: https://cloud.google.com/iam/docs/service-account-overview

[^7]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/82718604/2b4917d0-d66d-4db9-acf5-17b5c1b58b59/resumerishabh.pdf

[^8]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/82718604/6212e0be-8fbc-4409-901f-4ab80f8b3f49/Certifications-Cloud-Database.xlsx

[^9]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/images/82718604/53ad0c14-c2d4-4064-af40-2919b09b2809/image.jpg

[^10]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/82718604/4f30a1c4-0fd5-4ad8-a125-85d681fc8c03/Rishabh_Sinha_Resume_30.12.2025.docx

[^11]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/images/82718604/47799f0b-5cbb-4278-878e-8f6b16b82bc2/image.jpg

[^12]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/images/82718604/fba4d081-05e7-4472-ae6f-c77e35abe8ec/image.jpg

[^13]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/images/82718604/46c0305d-ac2b-4c77-aa37-12cc05691abc/image.jpg

[^14]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/images/82718604/d87dfdf8-c237-40b9-8b5a-0626c7b20187/image.jpg

[^15]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/images/82718604/b667d7ca-64d6-4c21-bfd4-58dcae724961/image.jpg

[^16]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/images/82718604/f0530c20-8935-482d-9cee-aa66c4cd3c91/image.jpg

[^17]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/images/82718604/8ecc0eb1-bb85-4a0f-af59-4f6c9736f134/image.jpg

[^18]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/images/82718604/af26d86d-add4-4904-a412-e55f0b2de819/image.jpg

[^19]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/images/82718604/1abf9d7d-95cb-4fdc-ba30-708a75e31b58/image.jpg

[^20]: https://stackoverflow.com/questions/57453468/google-cloud-credentials-with-terraform

[^21]: https://www.youtube.com/watch?v=5utoA5gnKQ4

[^22]: https://cloud.google.com/docs/terraform/authentication?hl=ko

[^23]: https://www.scalr.com/blog/getting-started-with-the-google-cloud-terraform-provider

[^24]: https://www.youtube.com/watch?v=UaRzdTTq9O4

[^25]: https://scalr.com/blog/getting-started-with-the-google-cloud-terraform-provider

[^26]: https://www.reddit.com/r/devops/comments/1ecyzp1/terraform_google_cloud_function_and_application/

[^27]: https://www.reddit.com/r/Terraform/comments/s8prqv/is_there_a_way_to_provide_credentials_other_than/

[^28]: https://www.youtube.com/watch?v=KilW1B8gxW4

[^29]: https://stackoverflow.com/questions/68290090/set-up-google-cloud-platform-gcp-authentication-for-terraform-cloud

[^30]: https://controlmonkey.io/resource/gcp-terraform-authentication-guide/

[^31]: https://stackoverflow.com/questions/68290090/set-up-google-cloud-platform-gcp-authentication-for-terraform-cloud/74362252

[^32]: https://cloud.google.com/blog/products/identity-security/enable-keyless-access-to-gcp-with-workload-identity-federation

[^33]: https://www.reddit.com/r/googlecloud/comments/zhbfil/simple_way_to_pass_gcloud_credentials_to_a_docker/

[^34]: https://github.com/sassoftware/viya4-iac-gcp/blob/main/docs/user/TerraformGCPAuthentication.md

[^35]: https://www.youtube.com/watch?v=pzDO-Bw_zlA

