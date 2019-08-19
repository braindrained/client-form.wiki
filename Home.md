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
		style: { minWidth: 250, margin: '0 auto', float: 'none' }
	},
	sendForm: (e) => {
		const promise = new Promise((resolve, reject) => {
			yourFetch({ dataObject: e }).then((x) => {
				if (x.succeed) {
					resolve({ succeed: true, message: 'success mesage' });
				} else {
					reject({ succeed: false, message: 'error message' });
				}
			});
		});
		return promise;
	},
	key: 'randomKey'
}}/>
```

### Text Field
```sh
{
	type: 'text', // string,  specify input type attribute
	onlyNumber: false, // optional number, for numeric only field
	placeholder: '', // optional string, specify input placeholder attribute
	name: 'camelCaseName', // string, specify input name and id attribute
	label: { text: '', style: {}, className: '' }, // optional object, specify the label
	value: '', // optional string or number, specify the field value
	isRequired: true, // optional bool, specify if mandatory
	disabled: false, // optional bool, specify if the field must be disabled
	errorMessage: '', // optional string, specify the error message
	className: '', // optional string, specify the class
	style: {}, // optional object, specify the inline style
	updateOnChange: false, // optional bool, specify if needed
	limitChar: 20, // optional number, limit char number
	currency: false, // optional bool, add a dot every 3 digit
	unit: '€' // optional string or component, add unit on the right of the text input
	autoComplete: 'new-password' // optional string, add a autocomplete attribute to the text input
}
```

### CheckBox
```sh
{
	name: 'camelCaseName', // string, specify input name and id attribute
	label: { text: '', style: {}, className: '' }, // optional object, specify the label
	value: false, // bool, specify the field value
	className: '', // optional string, specify the class
	style: {}, // optional object, specify the inline style
	customSvg: {}, // optional object, override the checkbox appearence, see above for usage
	default: true, // optional bool, specify the default value
}

customSvg example:

	// this is just if you don't want to use jsx (you can just use jsx if you want)
	import { createElement, Fragment } from 'react';
	const el = createElement;

	customSvg: {
		svgProps: { width: 36, height: 24, viewBox: '0 0 36 24' },
		forTrue: el(Fragment, null,
			el('rect', {
				width: 30, height: 16, rx: 8, ry: 8, x: 4, y: 4,
				style: { fill: 'rgb(0, 132, 255)', strokeWidth: 2, stroke: 'rgb(0, 132, 255)' }
			}),
			el('circle', { cx: 26, cy: 12, r: 7, style: { fill: 'rgb(255, 255, 255)' } })
		),
		forFalse: el(Fragment, null,
			el('rect', {
				width: 30, height: 16, rx: 8, ry: 8, x: 4, y: 4,
				style: { fill: 'rgb(216, 216, 223)', strokeWidth: 2, stroke: 'rgb(216, 216, 223)' } }),
			el('circle', { cx: 12, cy: 12, r: 7, style: { fill: 'rgb(255, 255, 255)' } })
		)
	}
```

### Radio
```sh
{
	name: 'camelCaseName', // string, specify input name and id attribute
	label: { text: '', style: {}, className: '' }, // optional object, specify the label
	value: false, // bool, specify the field value
	className: '', // optional string, specify the class
	style: {}, // optional object, specify the inline style
	options: [
		{ value: 1, label: 'N.D.', className: 'first' },
		{ value: 2, label: 'Yes', className: 'central' },
		{ value: 3, label: 'No', className: 'last' },
	],
	hideRadio: false, // optional bool, override default radio appearence (specify className in options)
	default: 1, // optional bool, string, number, specify the default value
}
```

### Select
```sh
{
	name: 'camelCaseName', // string, specify input name and id attribute
	label: { text: '', style: {}, className: '' }, // optional object, specify the label
	value: 1, // optional string, number, bool, specify the field initial value
	className: '', // optional string, specify the class
	style: {}, // optional object, specify the inline style
	options: [
		{ value: 1, label: 'N.D.', className: 'first' },
		{ value: 2, label: 'Yes', className: 'central' },
		{ value: 3, label: 'No', className: 'last' },
	],
	default: 1, // optional bool, string, number, specify the default value
	isRequired: true, // optional bool, specify if mandatory
	disabled: false, // optional bool, specify if the field must be disabled
	errorMessage: '', // optional string, specify the error message
}
```

### TextArea
```sh
{
	name: 'camelCaseName', // string, specify input name and id attribute
	label: { text: '', style: {}, className: '' }, // optional object, specify the label
	value: '', // optional string, specify the field initial value
	placeholder: '', // optional string, specify input placeholder attribute
	className: '', // optional string, specify the class
	style: {}, // optional object, specify the inline style
	isRequired: true, // optional bool, specify if mandatory
	disabled: false, // optional bool, specify if the field must be disabled
	errorMessage: '', // optional string, specify the error message
	updateOnChange: false, // optional bool, specify if needed
	limitChar: 4000, // optional number, limit char number
}
```

