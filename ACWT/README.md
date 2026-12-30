# Atomy Cloud W² Tools

Atomy Cloud W² Tools (ACWT) helps WooCommerce store administrators organize brands, assign images and review catalog changes before applying them. The free edition includes **Brands**, **Categories** and **Canvas Builder**. These tools work with your WordPress Media Library without an Atomy Cloud account or license.

## Requirements

- WordPress 6.5 or later, PHP 8.1 or later and active WooCommerce.
- WooCommerce Product Brands must be enabled to use Brands. WooCommerce 9.6 or later is recommended.
- An administrator account with the appropriate product, taxonomy and upload permissions.

SVG imports require Safe SVG 2.5.1 or later and PHP DOM. JPG conversion requires GD or Imagick. Store-specific canvas views require the relevant WCFM plugins. These optional integrations are separate from basic category editing.

## Install

1. Back up your WordPress database and uploads. Install and activate WooCommerce.
2. In WordPress, open **Plugins → Add New Plugin → Upload Plugin** and select the individual `atomy-cloud-w2-tools.zip` plugin package. A download of this entire repository is not an installable plugin.
3. Choose **Install Now**, then **Activate Plugin**.
4. Open **Atomy Cloud → Tools**. You can also use **Settings** on the plugin’s row in **Installed Plugins**.

If you have an older `acwt` installation, deactivate its companion and base before activating the directory version. Keep one base active. Existing settings and media use the same identifiers.

## Try it with local images

1. Open **Brands**. Upload a UTF-8 text file with one brand name per line. Review the created, skipped and failed counts. Existing names are skipped.
2. Choose **Brands** or **Categories** and run **Scan**. Select a row with a missing image, choose an image from the Media Library and review the selection before updating it. Existing valid thumbnails are preserved.
3. Open **Canvas Builder**. Start with a blank workspace or an existing category tree. Save your draft, review the proposed changes, then apply them. Review a product in Quick Edit before confirming a change. Reload the product if another administrator modified it.

## Optional repository search

The image source starts empty. For a collection you are authorized to use, open **Image source**, enter the HTTPS root address of a public GitHub repository and select **Use repository**. Do not enter credentials or a link to a file or branch. This code repository is separate from the image collection.

Use `assets/brands/<brand-slug>/variants/` and `assets/categories/<category-slug>/variants/` on the collection's default branch. Search by name, review the available versions and select the image you want. **Import to Media Library** saves a copy without changing a term.

Saving the source does not contact GitHub. Repository lookups, scans, previews and imports can send the server IP address, repository, revision and tree or file identifiers to GitHub. Matching runs locally. Advanced catalog sync separately requests a reviewed release asset when an administrator confirms the transfer. GitHub may limit access. See the [GitHub Terms of Service](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service) and [GitHub Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

Only use artwork you have permission to reproduce. Check attribution and trademark requirements for each collection. The plugin license does not grant rights to downloaded images.

## Data and removal

Reset the source before deactivation if you want to disconnect it and remove its managed snapshots. Reset keeps imported attachments and assigned images. Removing the plugin preserves store records, settings and drafts. Back up uploads and the database together if using the optional offline catalog.

## License

ACWT FREE is distributed under [GPL-2.0-or-later](https://www.gnu.org/licenses/gpl-2.0.html). The plugin ZIP includes the license and attribution notice. A separately distributed PRO add-on supplies additional features.
