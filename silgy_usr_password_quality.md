### `int silgy_usr_password_quality(const char *passwd)`

### Description

Assesses password quality.

### Returns

Returns OK or one of the error codes:

* ERR_PASSWORD_TOO_SHORT
* ERR_IN_10_COMMON_PASSWORDS
* ERR_IN_100_COMMON_PASSWORDS
* ERR_IN_1000_COMMON_PASSWORDS
* ERR_IN_10000_COMMON_PASSWORDS

### Notes

Requires [USERS](https://github.com/silgy/silgy/wiki/Silgy-compilation-switches#users) compilation switch.
