# ValidatableObject

Generic class which allows to specify validation rules over properties. In this example we will create a simple registration form with some validation. User registers with email and password. Both information are required, email has a specific format and password has to be strong. So lets create some validation rule.

    public class IsNotNullOrEmptyRule : IValidationRule<string>
    {
        public string ValidationMessage { get; set; }

        public bool Check(string value) => !(value == null || string.IsNullOrWhiteSpace(value.ToString()));
    }

For email and password validation use `EmailRule` and `PasswordRule`. In view model specify Email and Password validatable properties.

    public ValidatableObject<string> Email { get; set; }
    public ValidatableObject<string> Password { get; set; }

Initialize properties and set validation rules. Set `validateOnEdit` true to execute validation whenever a value changes. `PasswordRule` has options to specify minimal length and required characters. 

    Email = new ValidatableObject<string>(true);
    Email.RegisterValidationRule(new IsNotNullOrEmptyRule() { ValidationMessage = "Email is required." });
    Email.RegisterValidationRule(new EmailRule() { ValidationMessage = "Provide The valid email address." });

    Password = new ValidatableObject<string>(true);
    Password.RegisterValidationRule(new IsNotNullOrEmptyRule() { ValidationMessage = "Password is required." });
    Password.RegisterValidationRule(new PasswordRule(false, true, true, true, 8) { ValidationMessage = "Passwords must be 8 more characters in length. Must contain at least 1 upper, 1 numeric and 1 special character." });
