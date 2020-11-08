# Git Push

The git push command is used to upload local repository content to a remote repository. Pushing is how you transfer commits from your local repository to a remote repo. We already touched on `git push` previously so when you feel that changes you've made are ready to be sent to GitHub you push your changes.

Let us make changes to our project edit the style.css file and paste this code to it

```css
body {
   display: flex;
   justify-content: center;
   align-items: center;
   font-family: 'Codystar';
   background: black;
   background-image: url('data:image/svg+xml,%3Csvg width="42" height="44" viewBox="0 0 42 44" xmlns="http://www.w3.org/2000/svg"%3E%3Cg id="Page-1" fill="none" fill-rule="evenodd"%3E%3Cg id="brick-wall" fill="%239C92AC" fill-opacity="0.4"%3E%3Cpath d="M0 0h42v44H0V0zm1 1h40v20H1V1zM0 23h20v20H0V23zm22 0h20v20H22V23z"/%3E%3C/g%3E%3C/g%3E%3C/svg%3E');
}
```
Add the style tag in index.html file in between the `</title>` and `<style>` tag
```html
<title></title>
	  <link rel="stylesheet" type="text/css" href="style.css">
<style type="text/css"></style>
```
Run the file and see the changes, then push them

    # Pushing changes
      $ git add .
      $ git commit -m "For CSS, added the background image, for HTML added a style tag"
      $ git push -u origin main

