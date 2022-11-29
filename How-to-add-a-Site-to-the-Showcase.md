This posts documents how to do the following:


1. Manage Showcase Site submissions
2. Add a new site to the showcase



# Manage Showcase Site submissions

We use the JetPack contact form plugin to accept showcase site submissions.

### Viewing Submissions 
- Click the `Feedback` icon in wp-admin

### Removing Submissions 
- Remove site submission by either marking it as `Spam` or as `Trash`

# Add a new site to the showcase
Each site contains the following information:
- Post Title
- Post Content
- Associated `Tag`, `Category`
- Custom Fields
  - `domain`
  - `screenshot`  
  - `author`
  - `country`
  - `theme`
  - `date_launched`

### Custom Fields

The site submission should include all the data necessary to create a site seeing that all fields are required on the form.

Add these custom fields to each post:

| Field | Description | Example |
| --- | --- | --- |
| `domain` (Required) | URL of the site | https://www.wordpress.org  |
| `screenshot` | URL of image that replaces the auto-generated thumbnail ([Context](https://github.com/WordPress/wporg-showcase-2022/issues/31)) | https://www.wordpress.org/images/wordpressorg.png  |
| `author` | Author Name | Jack Nickleson |
| `country` | Location of site | Spain |
| `theme` | Name of the theme | Twenty Twenty-Two |
| `date_launched` | The date when the site was launched. | November 12, 2021 |

For help on adding custom fields, see [Custom Fields](https://wordpress.org/support/article/custom-fields/)
