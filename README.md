## Project scaffolding
> This is subject to change to allow for growth. Based on current assumptions and knowledge.
.	
├─── src
│	  ├── config (db conenction and pooling)
│	  ├── controllers (handling and rediercitng requrests)
│	  ├── middlewares (auth, )
│	  ├── routes
│	  ├── services
│	  ├── tests
│	  ├── utils
			├── CONSTANTS/RESPONSES(w status codes)/VALIDATION SCHEMA/ MESSAGES
│	  ├── validations
│	  ├──
├─── .env
├─── .README.md <-- you are here :D

consts = FULLUPPERCASE
function names = lowerCebabCase

ids must be UUID
- 

backend validation - zod

use jsdoc on each function

access type:
1 = CUSTOMER
2 = MANAGER
3= ADMIN

token type:
1 for refresh
2 for access
