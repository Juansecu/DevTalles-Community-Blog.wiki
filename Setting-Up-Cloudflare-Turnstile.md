In order to set up Cloudflare Turnstile to allow secure connections
to the application's backend, you can follow any of the following methods.

## Using Terraform Templates (Recommended)

To deploy Cloudflare templates, it is necessary to:

- Have created an R2 bucket to store Terraform state
- Have configured the Cloudflare account with the necessary permissions
- Have the following environment variables set:

    - `AWS_ACCESS_KEY_ID` - the access key ID for R2 storage
    - `AWS_SECRET_ACCESS_KEY` - the secret access key for R2 storage
    - CLOUDFLARE_API_TOKEN - the API token for Cloudflare with permissions to manage R2 buckets and objects
    - `TF_VAR_account_id` - the Cloudflare account ID
    - `TF_VAR_turnstile_domains` - the domains where the Cloudflare Turnstile widget will be available
    - `TF_VAR_turnstile_mode` - the mode that Cloudflare Turstile will work. Available values: `non-interactive`, `invisible`, `managed`. Default value is `managed`
    - `TF_VAR_turnstile_name` - the human-readable name that the Cloudflare Turnstile will have

Once you meet the previous requirements, you can follow the next steps
to create a Cloudflare Turnstile widget using the Terraform tamplates
in this project's repository.

1. Navigate to `infrastructure/templates/cloudflare-templates` folder
   using the command `cd infrastructure/templates/cloudflare-templates`.
2. Set the following variables using `TF_VAR_var_name` environment variables:

    - `account_id`
    - `turnstile_domains`
    - `turnstile_mode`
    - `turnstile_name`

3. Make sure the Cloudflare API Token you use has the following permissions:

    - `Account:Workers R2 Data Catalog:Edit`
    - `Account:Workers R2 Storage:Edit`
    - `Account:Turnstile:Edit`

4. Use the command `terraform init` to initialize Terraform environment
   and install required providers.

    Note that is necessary to run the `init` command with the following `-backend-config` options:

    - `bucket` - the name of the R2 bucket
    - `endpoints` - the endpoint URL for R2 storage

    ```console
    $ terraform init \
        -backend-config="bucket=<bucket-name>" \
        -backend-config="endpoints={\"s3\": \"https://CLOUDFLARE_ACCOUNT_ID.r2.cloudflarestorage.com\"}"
    ```

5. Use the command `terraform apply` for applying the changes,
   and when you're prompted to confirm the changes and be sure everything is right,
   type `yes`, so Terraform proceeds to apply the requested changes.