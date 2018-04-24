## Access to private information

All information accessible via REST endpoints - food services, menus, etc - is public.
No user data is stored and no user authorisation is needed.

## File uploading

No files can be uploaded.

## SQL Injection

SQL injection protection is handled by Spring Data JPA.

## REST endpoints

REST endpoints are publicly accessible and some can be used to add database entries. These are for testing purposes and will be disabled when we launch the product.

## Parser info gathering

Currently the safety of downloaded menus are not verified, so if theoretically they were infected, we wouldn't have any antimeasures for it.