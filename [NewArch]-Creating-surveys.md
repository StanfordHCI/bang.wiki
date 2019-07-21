This is a WIP document for creating surveys using the code in the [newArch](https://github.com/StanfordHCI/bang/tree/newarch) branch. 

# Creating Surveys
1. You can develop surveys using any of the 3 endpoints (prod/dev/local), however, in order to run with a survey, the survey must be transferred to the production [endpoint] [website](https://bang-prod.deliveryweb.ru/surveys). From here, you will be able to run your experiments! If you don't have access, check that you have the necessary tokens stored in your browser. ([follow prod set up instructions here](https://github.com/StanfordHCI/bang/wiki/%5BNewArch%5D-Using-the-new-Bang-architecture-from-production)
2. Note that surveys created in prod will be stored on the server and not accessible via the local or dev endpoints unless you transfer manually or via JSON upload (recommended). Vice Versa applies if you develop surveys on local or dev endpoints.
3. Survey Properties (if confused, check if this document is up to date):
* _Choose file: option to upload JSON object to autofill survey
* _Question: question to be displayed. You can add tags to this to create dynamic questions:
* _insert name of users from the previous task round by adding the following tags (currently only includes survey partners, not current user):
> `team_partner_1`
> `team_partner_2`
> `team_partner_3`
* _Answer type:
`text` option allows text input response to the question
`select` option allows the creation of scales
