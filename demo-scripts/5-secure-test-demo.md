Before writing tests for any component with forms or user input, invoke the skill: @workspace review this component for security issues using the frontend-security-review skill, or api security review skill
The skill will identify security concerns that your tests should cover.

You can create a test-security-review skill.

`prompt`- check if my test files have any hardcoded credentials.
`prompt` - Audit this test for security issues
`prompt`- Review the tests to see if any PII data is exposed.
`prompt` - Review test data security in my E2E tests