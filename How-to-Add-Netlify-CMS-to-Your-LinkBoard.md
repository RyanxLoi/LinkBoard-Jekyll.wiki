Netlify CMS is an open source content management system that you can add to your static site. It allows you to edit your site without needing to use a text editor. This is a good solution if you want to manage your LinkBoard more conveniently.

The purpose of this tutorial is to show you how to add your own CMS to your LinkBoard.

You may check out the "with-cms" branch of this repository if you would like to have the project with the CMS included. If you prefer to add it manually, follow the steps below.

# Adding Netlify CMS to Your Project

First, you will need to add Netlify CMS to your project. Follow the instructions by [clicking here](https://www.netlifycms.org/docs/jekyll/) and following the tutorial up until the **Configuration** section.

Push the changes to your repository and if you are successful, you will be able to access the Netlify CMS.

# Editing the configuration

I have provided the code for the config file. In your `config.yml` file, copy and paste this code below.

```
backend:
  name: git-gateway
  branch: with-cms # Branch to update (optional; defaults to master)
media_folder: 'assets/'
collections:
- name: 'config'
  label: 'Settings and Links'
  editor:
    preview: false
  files:
    - label: 'Manage Links'
      name: 'links'
      file: '_data/links.yml'
      fields:
        - label: 'Links'
          name: 'links'
          widget: 'list'
          fields:
            - { label: Link Title, name: link_title, widget: string }
            - { label: Link URL, name: link_url, widget: string }
    - label: 'Edit Profile'
      name: 'profile'
      file: '_data/profile.yml'
      fields:
        - label: 'Site Title'
          name: 'title'
          widget: 'string'
          fields:
            - { label: Site title, name: title, widget: string }
        - label: 'Site Footer'
          name: 'footer'
          widget: 'string'
          fields:
            - { label: Footer Text, name: footer, widget: text }
        - label: 'Display Name'
          name: 'display_name'
          widget: 'string'
          fields:
            - { label: Display Name, name: display_name, widget: string }
        - label: 'Profile Picture'
          name: 'profile_pic'
          widget: 'image'
          fields:
            - { label: Profile Picture, name: profile_picture, widget: image }
        - label: 'Bio'
          name: 'bio'
          widget: 'string'
          fields:
            - { label: Bio, name: bio, widget: text }
        - label: 'Website URL'
          name: 'website'
          widget: 'string'
          fields:
            - { label: Website URL, name: website, widget: text }
        - label: 'Email'
          name: 'email'
          widget: 'string'
          fields:
            - { label: Email, name: email, widget: text }
        - label: 'Facebook URL'
          name: 'facebook'
          widget: 'string'
          fields:
            - { label: Facebook URL, name: facebook, widget: text }
        - label: 'Twitter URL'
          name: 'twitter'
          widget: 'string'
          fields:
            - { label: Twitter URL, name: twitter, widget: text }
        - label: 'LinkedIn URL'
          name: 'linkedin'
          widget: 'string'
          fields:
            - { label: LinkedIn URL, name: linkedin, widget: text }
```

Adding this will change the CMS such that you will be able to edit the profile fields and manage your links. You may edit, add and remove fields as you see fit.