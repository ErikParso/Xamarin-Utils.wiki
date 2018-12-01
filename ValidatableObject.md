# ValidatableObject

Generic class which allows to specify validation rules over properties. In this example we will create a simple registration form with email entry. Email is required and has specific format. Create validation rule to check, if email is set.

    public class IsNotNullOrEmptyRule : IValidationRule<string>
    {
        public string ValidationMessage { get; set; }

        public bool Check(string value) 
            => !(value == null || string.IsNullOrWhiteSpace(value.ToString()));
    }

For email format validation use predefined `EmailRule` class. In view model create an Email property.

    public ValidatableObject<string> Email { get; set; }

Initialize email property with `ValidatableObject` constructor. Parameter `validateOnEdit` determines, whether to execute validation whenever a value changes. Set validation rules using `RegisterValidationRule(IValidationRule<T> validationRule)` method. 

    Email = new ValidatableObject<string>(true);
    Email.RegisterValidationRule(new IsNotNullOrEmptyRule() { ValidationMessage = "Email is required." });
    Email.RegisterValidationRule(new EmailRule() { ValidationMessage = "Provide The valid email address." });

Set view model as binding context for registration page. In registration page create `Entry` for email with binding to `Email` property.
