# Organizational Chart

![](https://lucid.app/publicSegments/view/9fcfc690-f7b9-40b5-af2e-c2fce9d8d46b/image.png)

# Overview of Steps

In order for a new field to be added to the CMS, you should do the following:

1. Make the fields show up in Netlify
2. Add data via the Netlify administrative site
3. Specify the types of any fields and data so that Gatsby can read it
4. Add the data to the GraphiQL node tree
5. Change the query with the new fields and data to the appropriate page's JS file
6. Code a react component or edit an existing layout property with your field(s) and data
7. Test that everything works within the example-site

An example is below, but depending on the change, not every step below may be relevant. In general, the above steps should be used as a guideline. Please refer to the home page of this wiki if you need more background on how the various services are integrated within the project portal theme.

# Example: Project Page Change

Let's say, for example, you would like to add an FAQ section to the project details page.

## Make the fields show up in Netlify

Some knowledge of NetlifyCMS collections is helpful. You can look at the Collections section of the [NetlifyCMS docs](https://preview-auth-doc--netlify-cms-www.netlify.app/docs/quick-start/#app-file-structure) should you need more information than what is provided here.

Navigate to the [CMS file](https://github.com/thepolicylab-projectportals/project-portal-theme/blob/main/packages/project-portal-content-netlify/src/cms/cms.js).
File path: project-portal-theme/blob/main/packages/project-portal-content-netlify/src/cms/cms.js

Within the CMS initialization, the "collections" settings holds the list of pages, and within each page are the "fields" for each document, usually in front matter. We will be adding to the fields of the project section:

`{
            name: "faq",
            label: "FAQ",
            widget: "list",
            required: false,
            fields: [
              {
                name: "title",
                label: "Question",
                widget: "string",
                required: false,
                hint: "The heading which is shown before the user expands the text block",
              },`



You can make sure this shows up correctly in Netlify by changing the  [yml file](https://github.com/thepolicylab-projectportals/project-portal-theme/blob/main/packages/example-site/static/admin/config.yml) to `local-backend: true` , and then running in a terminal:
`npx netlify-cms-proxy-server`

Then, open a **new** terminal and run:
`yarn workspace example-site develop`

## Creating test data

Now you can go to the Netlify admin site from the localhost url for the example site and edit one of the existing sample projects or create a new one. Once you add data to your new field(s), the changes should show up in the project json files. 
Location: packages/example-site/content/project

## Define types for Gatsby

Within the Gatsby theme [types.js utility file](https://github.com/thepolicylab-projectportals/project-portal-theme/blob/main/packages/gatsby-theme-project-portal/utils/types.js), you will need to define the types for each field you will be adding by editing/creating an interface where the data will live. If you create a new interface, remember to add it to the module exports!

For this example, the FAQ section will live within the Project Details section, so we will edit the interface under projectTypeDefs:
'faq: [${TITLE_AND_TEXT_TYPE}]'

## Turn JSON nodes into project nodes

Currently, the nodes in the GraphiQL interface contain JSON information. You can read  [Part 5 of the Gatsby tutorial](https://www.gatsbyjs.com/docs/tutorial/getting-started/part-5/) to read more about this process using source plugins, but all we will need to do is add the fields to the [gatsby-node.js file within content-netlify](https://github.com/thepolicylab-projectportals/project-portal-theme/blob/main/packages/project-portal-content-netlify/gatsby-node.js), using the same information from the types definitions.

Within the fields for 'name: PROJECT_JSON_TYPE,' we will add:
'faq: {
          type: [TITLE_AND_TEXT_TYPE],
        },'


## Add the new fields to the page's query variable

The actual file you edit depends on the page where the data lives. Because the FAQ CMS data is for the project details, we will edit the [project-detail-page.js](https://github.com/thepolicylab-projectportals/project-portal-theme/blob/main/packages/gatsby-theme-project-portal/src/templates/project-detail-page.js) within the theme's templates.

The previous step should have put the appropriate nodes for your new fields in the tree, so let's run 'yarn workspace example-site develop' and go to the graphiQL page, select all the field nodes under the project tree, then add that query back to the project-detail-page.js file.

In our case, the query is:

'graphql`
  query ProjectDetailPageQuery($slug: String!) {
    project(slug: { eq: $slug }) {
      question
      title
      summary
      status
      opportunityCloses
      startDate
      endDate
      lastModified
      agency
      topics {
        ...TopicDetails
      }
      deliverable
      purpose
      expertise
      requirement
      keyDates
      priorResearch
      statusOfData
      fundingInfo
      emailContent
      mainContact {
        name
        title
        employer
        email
        image {
          childImageSharp {
            gatsbyImageData(
              width: 100
              height: 100
              placeholder: BLURRED
              layout: FIXED
            )
          }
        }
      }
      projectTeam {
        name
        title
        employer
        email
        image {
          childImageSharp {
            gatsbyImageData(
              width: 100
              height: 100
              placeholder: BLURRED
              layout: FIXED
            )
          }
        }
      }
      faq {
        text
        title
      }
    }
  }
`'

## Add your fields to the page of your choosing

The last step is to use your new fields within the TSX page you need! We will be editing the [ProjectDetail.tsx page](https://github.com/thepolicylab-projectportals/project-portal-theme/blob/main/packages/gatsby-theme-project-portal/src/components/ProjectDetail.tsx) for our example.
Location: gatsby-theme-project-portal/src/components/

Add your data/fields to the interface for ProjectDetailLayoutProps, making sure to use the same information from the types.js file:

'// (Optional) FAQ
  faq: {
    title: string
    text: string
  }[]'

We will also add 'faq' to the 'export const ProjectDetailLayout' section, and finally, use the field accordingly within the returned HTML content:

'{faq.map(({ title, text }, i) => (
                      <Accordion
                        key={"collapsibleList_" + i}
                        title={title}
                        text={text}
                      />
                    ))}'
