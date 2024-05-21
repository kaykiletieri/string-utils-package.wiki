Kayki.StringUtils not only helps with string manipulation but also provides convenient functions for validating common data formats such as email addresses, URLs, CPF (Brazilian Individual Taxpayer Registry), CNPJ (Brazilian National Registry of Legal Entities), and dates.

## Available Validations
### 1. Email Validation
The IsValidEmail function checks whether a given string represents a valid email address.

```cs
using Kayki.StringUtils;

bool isValidEmail = ValidationHelper.IsValidEmail("example@example.com");
```
### 2. URL Validation
The IsValidUrl function verifies whether a given string is a valid URL.

```cs
using Kayki.StringUtils;

bool isValidUrl = ValidationHelper.IsValidUrl("https://www.example.com");
```
### 3. CPF Validation
The IsValidCpf function validates Brazilian Individual Taxpayer Registry (CPF) numbers.

```cs
using Kayki.StringUtils;

bool isValidCpf = ValidationHelper.IsValidCpf("123.456.789-09");
```
### 4. CNPJ Validation
The IsValidCnpj function checks the validity of Brazilian National Registry of Legal Entities (CNPJ) numbers.

```cs
using Kayki.StringUtils;

bool isValidCnpj = ValidationHelper.IsValidCnpj("12.345.678/0001-90");
```
### 5. Date Validation
The IsValidDate function verifies whether a given string represents a valid date according to the specified format.

```cs
using Kayki.StringUtils;

bool isValidDate = ValidationHelper.IsValidDate("31/12/2023", "dd/MM/yyyy");
```

### 6. CEP Validation
The IsValidCep function validates Brazilian postal codes (CEP).

```cs
using Kayki.StringUtils;

bool isValidCep = ValidationHelper.IsValidCep("12345-678");
```
### 7. Password Validation
The IsValidPassword function checks whether a given string meets the specified password requirements, such as length, presence of uppercase letters, lowercase letters, digits, and special characters.

```cs
using Kayki.StringUtils;

bool isValidPassword = ValidationHelper.IsValidPassword("Password1!", 8, true, true, true, true);
```
## Example Usage
Here's how you can use these validation functions in your code:

```cs
using Kayki.StringUtils;

bool isValidEmail = ValidationHelper.IsValidEmail("example@example.com");
bool isValidUrl = ValidationHelper.IsValidUrl("https://www.example.com");
bool isValidCpf = ValidationHelper.IsValidCpf("123.456.789-09");
bool isValidCnpj = ValidationHelper.IsValidCnpj("12.345.678/0001-90");
bool isValidDate = ValidationHelper.IsValidDate("31/12/2023", "dd/MM/yyyy");
bool isValidCep = ValidationHelper.IsValidCep("12345-678");
bool isValidPassword = ValidationHelper.IsValidPassword("Password1!", 8, true, true, true, true);
```