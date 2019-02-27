Welcome to the client-form wiki!

### Minimal setting
```sh
<Form {...{
	controls: [
		{
			control: 'text',
			type: 'text',
			name: 'firstName', // if label and placeholder are not specified this text will be the placeholder and label text decamelized
			limitChar: 25, // length check
		}
	],
	sendButton: {
		text: 'Save', // button value
		errorText: 'Error saving data', // button value on error
		succeedText: 'Saved!', // button value on success
		style: { minWidth: 250, margin: '0 auto', float: 'none' }
	},
	sendForm: (e) => { this.sendForm(e); }, // your function that fetch data
	key: 'randomKey',
	succeed: editSucceed, // bool, get it from the state
	isSent: editDataSpin, // bool, get it from the state
}}/>
```

### Text Field
```sh
{
	type: item.type, // string,  specify input type attribute
	onlyNumber: item.onlyNumber, // number, for numeric only field
	key: item.name, // string
	placeholder: item.placeholder, // optional string, specify input placeholder attribute
	name: item.name, // string, specify input name and id attribute
	label: item.label, // optional object, specify the label
	value: '', // optional string or number, specify the field value
	isRequired: true, // optional bool, specify if mandatory
	isValid: true, // optional bool, specify if invalid
	disabled: false, // optional bool, specify if the field must be disabled
	errorMessage: '', // optional string, specify the error message
	className: '', // optional string, specify the class
	style: item.style, // optional object, specify the inline style
	textAfter: item.textAfter, // optional object, specify a text after the input
	updateOnChange: item.updateOnChange, // optional bool, specify if 
	limitChar: item.limitChar, // optional number, limit char number
	currency: item.currency, // optional bool, add a dot every 3 digit
}
```