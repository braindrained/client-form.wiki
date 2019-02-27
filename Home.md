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