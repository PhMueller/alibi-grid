# Alibi Grid site

Site: https://phmueller.github.io/alibi-grid/

## Update the site

Do these steps in the project folder. The project folder is the parent of this folder.

1. Run `npm run build`.
2. Write the password on the first line of a file. Keep this file out of this folder.
3. Run `npm run lock -- --in dist/alibi-grid.html --out pages/index.html --password-file <file>`.
4. Run `git -C pages commit -am "Update the app"`.
5. Run `git -C pages push`.
6. Wait one minute.
7. Open the site.
8. Type the password.
