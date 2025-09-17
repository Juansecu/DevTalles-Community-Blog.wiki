<details>
    <summary>
        <strong>Table of contents</strong>
        (click to open)
    </summary>

- [Set up necessary resources using Terraform Templates (Recommended)](#using-terraform-templates-recommended)
- [Set up necessary resources manually](#setting-up-necessary-resources-manually)
    - [Creating Cloudflare R2 Bucket](#creating-cloudflare-r2-bucket)
        - [Configuring Cloudflare R2 Bucket](#configuring-cloudflare-r2-bucket)
            - [Add custom domain](#add-custom-domain)
            - [Add CORS policy](#add-cors-policy)
    - [Creating Cloudflare Turnstile Widget](#creating-cloudflare-turnstile-widget)
</details>

In order to set up the necessary Cloudflare infrastructure by the application, you can use any of the following methods:

- [Using Terraform Templates (Recommended)](#using-terraform-templates-recommended)
- [Setting Up Necessary Resources Manually](#setting-up-necessary-resources-manually)

## Using Terraform Templates (Recommended)

To deploy Cloudflare templates, it is necessary to:

- Have created an R2 bucket to store Terraform state
- Have configured a Cloudflare API Token with the following permissions:
    - `Account:Turnstile:Edit`
    - `Account:Workers R2 Data Catalog:Edit`
    - `Account:Workers R2 Storage:Edit`
- Have the following environment variables set:
    - `AWS_ACCESS_KEY_ID` - the access key ID for R2 storage
    - `AWS_SECRET_ACCESS_KEY` - the secret access key for R2 storage
    - CLOUDFLARE_API_TOKEN - the API token for Cloudflare with permissions to manage R2 buckets and objects
    - `TF_VAR_account_id` - the Cloudflare account ID
    - `TF_VAR_domain` - Primary domain for the project
    - `TF_VAR_r2_bucket_name` - Name for the R2 bucket to store user  avatar images and post images
    - `TF_VAR_r2_bucket_min_tls` - Minimum TLS version for the R2 bucket custom domain. Available values: `1.0`, `1.1`, `1.2`, `1.3`. Default value is `1.0`
    - `TF_VAR_r2_bucket_subdomain` - Subdomain for the R2 bucket custom domain (e.g., `static` for static.example.com). Default value is `static`
    - `TF_VAR_turnstile_domains` - the domains where the Cloudflare Turnstile widget will be available
    - `TF_VAR_turnstile_mode` - the mode that Cloudflare Turstile will work. Available values: `non-interactive`, `invisible`, `managed`. Default value is `managed`
    - `TF_VAR_turnstile_name` - the human-readable name that the Cloudflare Turnstile will have
    - `TF_VAR_zone_id` - Cloudflare Zone ID

Once you meet the previous requirements, you can follow the next steps
to deploy the necessary Cloudflare resources using the Terraform tamplates
in this project's repository.

1. Navigate to `infrastructure/templates/cloudflare-templates` folder
   using the command `cd infrastructure/templates/cloudflare-templates`.
2. Use the command `terraform init` to initialize Terraform environment
   and install required providers.

    Note that it is necessary to run the `init` command
    with the following `-backend-config` options:

    - `bucket` - the name of the R2 bucket
    - `endpoints` - the endpoint URL for R2 storage

    ```console
    $ terraform init \
        -backend-config="bucket=<bucket-name>" \
        -backend-config="endpoints={\"s3\": \"https://CLOUDFLARE_ACCOUNT_ID.r2.cloudflarestorage.com\"}"
    ```
3. Use the command `terraform apply` for applying the changes,
   and when you're prompted to confirm the changes and be sure everything is right,
   type `yes`, so Terraform proceeds to apply the requested changes.

## Setting Up Necessary Resources Manually

For setting up the necessary Cloudflare resources manually,
you will need to sign in to your Cloudflare account here.

Once you sign in to your Cloudflare account,
you can follow the next steps for setting up the necessary resources manually:

### Creating Cloudflare R2 Bucket

1. In the sidebar, expand the option `R2 object storage`, and click the `Overview` sub-option.

    ![Cloudflare R2 Menu](images/cloudflare-r2-bucket-menu.png 'Cloudflare R2 Menu')
2. Click the `Create bucket` button.

    ![Create Cloudflare R2 Bucket Button](images/cloudflare-r2-create-bucket-button.png 'Create Cloudflare R2 Bucket Button')
3. Fill in the creation form and click the `Create bucket` button.

    ![Cloudflare R2 Bucket Creation Form](images/cloudflare-r2-bucket-creation-form.png 'Cloudflare R2 Bucket Creation Form')

#### Configuring Cloudflare R2 Bucket

In order to allow the application to store and access the resources
stored in the created Cloudflare R2 bucket,
it is necessary to apply the following configurations to the bucket:

- [Add custom domain](#add-custom-domain)
- [Add CORS policy](#add-cors-policy)

##### Add Custom Domain

1. From the overview page of your bucket, click the `Settings` tab.

    ![Cloudflare R2 Bucket Tabs](images/cloudflare-r2-bucket-tabs.png 'Cloudflare R2 Bucket Tabs')
2. In the sidebar, select the option `Custom Domains`.

    ![Cloudflare R2 Bucket Custom Domains Option](images/cloudflare-r2-bucket-custom-domains-option.png 'Cloudflare R2 Bucket Custom Domains Option')
3. Click the `Add` button.

    ![Cloudflare R2 Bucket Add Custom Domain Button](images/cloudflare-r2-bucket-add-custom-domain-button.png 'Cloudflare R2 Bucket Add Custom Domain Button')
4. Fill in the custom domain for your bucket and click the `Continue` button.

    Optionally, you can also set a minimum TLS version by clicking the `Minimum TLS version (advanced)` option.

    ![Cloudflare R2 Bucket Add Custom Domain Form](images/cloudflare-r2-bucket-add-custom-domain-form.png 'Cloudflare R2 Bucket Add Custom Domain Form')
5. Click the `Connect domain` button,
   so Cloudflare proceeds to create the necessary `CNAME` record
   for public access to your bucket's resources.

    ![Cloudflare R2 Bucket Custom Domain Record Preview](images/cloudflare-r2-bucket-custom-domain-record-preview.png 'Cloudflare R2 Bucket Custom Domain Record Preview')

##### Add CORS Policy

1. From the overview page of your bucket, click the `Settings` tab.

    ![Cloudflare R2 Bucket Tabs](images/cloudflare-r2-bucket-tabs.png 'Cloudflare R2 Bucket Tabs')
2. In the sidebar, select the option `CORS Policy`.

    ![Cloudflare R2 Bucket CORS Policy Option](images/cloudflare-r2-bucket-cors-policy-option.png 'Cloudflare R2 Bucket CORS Policy Option')
3. Click the `Add` button.

    ![Cloudflare R2 Bucket Add CORS Policy Button](images/cloudflare-r2-bucket-add-cors-policy-button.png 'Cloudflare R2 Bucket Add CORS Policy Button')
4. Set your desired CORS Policy and click the `Save` button.

    ![Cloudflare R2 Bucket Add CORS Policy Form](images/cloudflare-r2-bucket-add-cors-policy-form.png 'Cloudflare R2 Bucket Add CORS Policy Form')

### Creating Cloudflare Turnstile Widget

1. In the sidebar, expand the option `R2 object storage`, and click the `Overview` sub-option.

    ![Cloudflare Turnstile Menu](images/cloudflare-turnstile-menu.png 'Cloudflare Turnstile Menu')
2. Click the `Add widget` button.

    ![Create Cloudflare Turnstile Widget Button](images/cloudflare-turnstile-add-widget-button.png 'Create Cloudflare Turnstile Widget Button')
3. Fill in the name for the new Cloudflare Turnstile widget.

    ![Cloudflare Turnstile Widget Name Field](images/cloudflare-turnstile-name-field.png 'Cloudflare Turnstile Widget Name Field')
4. Now add the hostnames where your Cloudflare Turnstile widget will be added.

    1. Click the `Add Hostnames` button.

        ![Cloudflare Turnstile Add Hostnames Button](images/cloudflare-turnstile-add-hostnames-button.png 'Cloudflare Turnstile Add Hostnames Button')
    2. Type in the hostname you want to use your Cloudflare Turnstile widget on,
       and then click the `Add` button,
       or select any domain you are already managing with Cloudflare.

        ![Cloudflare Turnstile Add Hostname Button](images/cloudflare-turnstile-add-hostname-button.png 'Cloudflare Turnstile Add Hostname Button')

        **Note:** Only add `localhost` for local development.
        Never use it for production environments.

    3. Once you're done adding the desired hostnames, click the `Add` button.

        ![Cloudflare Turnstile Finish Adding Hostnames Button](images/cloudflare-turnstile-finish-adding-hostnames-button.png 'Cloudflare Turnstile Finish Adding Hostnames Button')

5. Select the widget mode, so Cloudflare Turnstile
   knows how it must be displayed on your websites.

    ![Cloudflare Turnstile Mode](images/cloudflare-turnstile-mode.png 'Cloudflare Turnstile Mode')

6. Click the `Create` button.

    ![Cloudflate Turnstile Create Button](images/cloudflare-turnstile-create-button.png 'Cloudflate Turnstile Create Button')