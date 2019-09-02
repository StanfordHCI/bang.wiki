This is a WIP document for creating surveys using the code in the [newArch](https://github.com/StanfordHCI/bang/tree/newarch) branch. 

# Creating Surveys
1. You can develop surveys using any of the 3 endpoints (prod/dev/local)
- In order to use a survey live, the survey must be transferred to the production [endpoint](https://bang-prod.deliveryweb.ru/surveys)
- If you don't have access to the prod website, check that you have the necessary tokens stored in your browser. You can [follow prod set up instructions here](https://github.com/StanfordHCI/bang/wiki/%5BNewArch%5D-Using-the-new-Bang-architecture-from-production)
- Note that surveys created in prod will be stored on the server and not accessible via the local or dev endpoints unless you transfer manually or via JSON upload (recommended). Vice Versa applies if you develop surveys on local or dev endpoints.
2. Survey Properties (if confused, check if this document is up to date):
- Choose file: option to upload JSON object to autofill survey
- Question: question to be displayed. You can add tags to this to create dynamic questions:
- insert name of users from the previous task round by adding the following tags (includes survey partners and current user's own name):

> `user_own_name`

> `team_partner_1`

> `team_partner_2`

> `team_partner_3`
- Answer type:
`text` option allows text input response to the question
`select` option allows the creation of scales
