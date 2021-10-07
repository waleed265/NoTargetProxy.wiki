## Ready State
- Task received from Architect
- Received API requirement specification excel sheet
- Received Style Guidelines template

## Processing
- Create API specification/swagger file according to style guides
- Fix/Remove issues identified in swagger file
- The API specification Linter tools will be used to verify swagger file whether it is generated as per defined style guides 
- The swagger file will be pushed to source code repository
- Swagger will be used to generate the mock server. There are multiple option for mock server generation
	- If mock server is generated on hosted server with specific domain than designer will be responsible to deploy the mock server on hosted machine
		- Hosted machine can be on cloud/premise
	- Developer (Frontend/Consumer) will generated the mock server on local development machine if designer has not generated mock server on hosted machine

## Done State
- Swagger files are defined
- Mock Server generation (Cloud/Premise) - Optional
- Initiate tasks (Task management tools are utilized e.g. Monday.com)
	- Initiate the “API Contract testing/Verification” step 
	- Provide the source code repository link to download the swagger file
- Move the assigned task to architect for verification/review