# User

| Name       | Data Type | Flags            | Description                                       | Example                          |
|------------|-----------|------------------|---------------------------------------------------|----------------------------------|
| username   | String    | unique, required | User online identifier                            | mtbsickrider                     |
| hash       | String    |                  | password hashed with salt, generated with crypto  | hfoiae834820fsao2034unfowe823491 |
| salt       | String    |                  | salt to hash with password, generated with crypto | 0weas202wi2                      |
| email      | String    | unique, required | email user, must end with .edu                    | enriquejosepadilla@gmail.com     |
| university | String    | required         | University user goes to                           | San Jose State University        |
| firstName  | String    | required         | First Name                                        | Enrique                          |
| lastName   | String    | required         | Last Name                                         | Padilla                          |
| createdAt  | Date      | required         | Date when created, automatically generated        | 05/13/2016                       |