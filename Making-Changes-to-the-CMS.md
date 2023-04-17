# How to add new data fields to the CMS:

Within the repo project-portal-theme, the following files will need to be updated:

## Project-portal-content-netlify > src > cms > cms.js
_This edit makes sure that the fields show up in Netlify_

Most likely, you will be adding to the collections section.
You can use a similar {} as an example and edit as needed. If you need to access docs within a site, note the ‘folder’ option

You can make sure this shows up correctly in Netlify by changing the yml file (example-site > static > admin > config.yml) to local-backend: true , and then running in a terminal:
`npx netlify-cms-proxy-server`
Then open a **new** terminal and run:
`yarn workspace example-site develop`

## packages/example-site/static/admin/config.yml
_This edit creates test data you will use later_

Now you can go to the Netlify admin for the example site and edit one of the existing sample projects or create a new one. Once you add data to your new field(s), the changes should show up in the project json files. 
Location: packages/example-site/content/project

## Gatsby-theme-project-portal > utils > types.js
_This edit allows gatsby TypeScript to read the stuff from Netlify correctly (remember, typescript variables/data must have a type)_

You will need to edit/create an interface within this file based on where the data will live (if it will be for the project details, edit the interface under ‘projectTypeDefs =’)

## Project-portal-content-netlify > gatsby-node.js
_This edit makes it possible for gastby to pull data from netlify to its node tree_

Look for name: PROJECT_JSON_TYPE, which is where you will put the new data that matches the CMS. You should also make sure to use the same information from the types.js file


## Gatsby-theme-project-portal > src > templates > project-detail-page.js
_This edits the graphQL query so info is pulled from the data layer into the page_

The actual file you edit depends on the page where the data lives. If the cms data is for the project details, you would edit the project-detail-page.js file

You should run yarn workspace example-site develop and go to the graphQL page to make sure you can correctly access the data with a query, then add that query to the project-detail-page.js file

## Gatsby-theme-project-portal > src > components > (most likely ProjectDetail.tsx)
_This edit actually puts the data on the page_

Add your data/fields to the interface for ProjectDetailLayoutProps, making sure to use the same information from the types.js file
