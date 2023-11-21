```python
import random 
from faker import Faker
from datetime import datetime
```

- Imports the random, Faker, and datetime modules. Random will be used to generate random data, Faker will be used to generate fake names/emails, and datetime will be used for timestamps.

```python
def generate_dummy_emails(num_emails):
  fake = Faker()
  domain = "@gmail.com"
  dummy_emails_set = set()

  while len(dummy_emails_set) < num_emails:
    first_name = fake.first_name().lower()
    last_name = fake.last_name().lower()
    email = f"{first_name}.{last_name}{domain}"
    dummy_emails_set.add(email)

  return list(dummy_emails_set)
```


> Generates a list of random fake emails.

- Uses Faker to generate random first and last names
- Concatenates first name, last name, and @gmail.com to create email
- Stores emails in a set to ensure no duplicates
- Converts to a list and returns

```python
def log_emails_to_file(emails, filename):
  with open(filename, "w") as file:
    for email in emails:
      file.write(f"{email}\n")
```

> Logs the list of emails to a file.

- Opens the file in write mode
- Iterates through the list of emails
- Writes each one to the file on a new line

```python
def main():
  # collect user input
  # generate emails
  # log to file
  
if __name__ == "__main__":
  main()
```

> The main function:

- Gets number of emails to generate from user
- Calls generate_dummy_emails
- Gets current timestamp
- Calls log_emails_to_file to save to a file
- Prints output
```