This document describes the various form input types available in the Chingu Dashboard and how to use them.

Input types are defined here https://github.com/chingu-x/chingu-dashboard-be/blob/dev/prisma/seed/data/input-types.ts

## input types 
### text
Multi-line text input
default (textArea)

![input-1](https://github.com/user-attachments/assets/2281a806-9ab0-4689-951a-c89791cffc0e)

### shortText
one line text

### url
URL input with validation

![input-2](https://github.com/user-attachments/assets/1c30c20b-f2a3-455a-973c-acd145a545af)

### radio
Single-choice radio button selection

![input-3](https://github.com/user-attachments/assets/74ab0eb0-dcf7-41d1-930a-0f157372f15b)

In the question configuration, each option includes both a text template like `{{greenRocket}}` and a corresponding parseConfig object that specifies the icon name and URL. For example, an option might be configured as:
```javascript
...
{
    text: "{{greenRocket}} We have had a good start!",
    parseConfig: {
        icon: "greenRocket",
        iconUrl: ".../greenRocket.png"
    }
}
```
When the input type is `radio`, the frontend can use the parseConfig to replace any template pattern `{{iconName}}` with the corresponding icon image. This allows for consistent icon mapping and easy icon asset management.

![input-4](https://github.com/user-attachments/assets/b8eb2071-5b2e-4ea4-be10-0ab7d7dbc630)

### radioGroup
Group of radio buttons
“radio group” is a group of questions (subQuestions in the database), they all have the same choices, and the same question ( question is saved in the “parent” question)

![input-5](https://github.com/user-attachments/assets/b4860e07-e58c-4e0a-ba33-62d3a866b3cc)

### checkbox
users Multiple-choice checkbox selection 

![input-6](https://github.com/user-attachments/assets/eb71f488-9b29-4304-9512-4c5bcae94979)

### teamMembersCheckbox
checkboxes with team member, frontend to render the choices, and send selected as text back to the backend, e.g. `Jane, Jackson`

![input-7](https://github.com/user-attachments/assets/3fcfbd9f-d19e-4edb-856d-59b253187f83)

### number
Numeric input

### boolean
This could be a “yes/no”, “true/false” etc question. Each boolean question uses parseConfig to define the labels and their corresponding values.

The question is formatted with choice labels in a template string, followed by the question text:

`{{yes,no}}Did you deploy to Production at the end of the sprint?`

The parseConfig for this would look like:
```javascript
...
parseConfig: {
yes: "Yes",
no: "No"
}
```

> [!IMPORTANT]
> Note that in the parseConfig object:
> - The `yes` property defines the display text for the true value
> - The `no` property defines the display text for the false value
> - The template labels (`{{yes,no}}`) must match the parseConfig property names
> 
> This format allows you to customize how boolean choices are displayed to users while maintaining consistent true/false mapping in the backend.

![input-8](https://github.com/user-attachments/assets/82c37536-40ea-4f6e-a426-7b16a335a426)

### scale
Scale text will be stored in the question in `{{1,10}}` brackets.
Scale questions use parseConfig and optionGroup to create a numeric rating system with labeled endpoints. The question format combines scale labels within template brackets:

`{{Not Likely,Extremely Likely}}On a scale of 0-10, how likely are you to suggest Chingu to a friend or colleague?`

The configuration includes:
```javascript
...
parseConfig: {
min: "Not Likely",
max: "Extremely Likely"
}
optionGroup: {
name: "chingu-scale",
optionChoices: [1,2,3,4,5,6,7,8,9,10]
}
```
> [!IMPORTANT]
> The parseConfig defines the scale's endpoint labels, while the optionGroup creates the numeric choices available to users. The frontend uses this configuration to render a scale from 1-10 where:
> - "Not Likely" labels the minimum end (1)
> - "Extremely Likely" labels the maximum end (10)

![input-9](https://github.com/user-attachments/assets/513de25b-9611-47b3-b145-44d963facfc6)

### noInputImage
Display-only image with no input

![image](https://github.com/user-attachments/assets/50228941-94ee-47f8-ad40-32a131c7e476)

### noInputText
Display-only text with no input

![image](https://github.com/user-attachments/assets/fb812610-c961-4a5b-ac2e-f837e1530ef3)

### dropdown
![image](https://github.com/user-attachments/assets/5d1a630e-380f-49cd-ad51-b557b7770e4e)

### dropdownCountryCode
This is a special type of dropdown, where choices do not come from the database. For country codes, they will come from the `ISO-3166-1 package`, populated by the frontend. The frontend will then send the selection to the backend as a "text". We will be able to use the same package to decode the country codes for display, search or sort.

![image](https://github.com/user-attachments/assets/34b3a0ea-df64-4b02-b675-a0200e867cd6)

### dropdownTimezone
This is similar to dropdown country, package used is [placeholder]


## Parse Options

The system supports parsing options in both question text and option choice text. Parse options are specified using double curly braces `{{ }}` and can be used to add special functionality.

### Question Parse Options

Parse options can be included in the question text and/or stored in the `parseConfig` field of the Question model.

#### Icons for Text Inputs

To add an icon to a text input:

```
{{icon: iconName}} What is your question?
```

The `parseConfig` would contain:

```json
{
  "icon": "iconName"
}
```

#### Role-based Visibility for Questions

To hide a question for specific roles:

```
{{hidden-role: [1, 2]}} This question is hidden from roles 1 and 2
```

The `parseConfig` would contain:

```json
{
  "hidden-role": [1, 2]
}
```

To show a question only for specific roles:

```
{{applicableForRoles: [3, 4]}} This question is only shown for roles 3 and 4
```

The `parseConfig` would contain:

```json
{
  "applicableForRoles": [3, 4]
}
```

#### Scale Labels

For scale inputs, you can specify the min and max labels:

```
{{Not Likely,Extremely Likely}} How likely are you to recommend us?
```

The `parseConfig` would contain:

```json
{
  "min": "Not Likely",
  "max": "Extremely Likely"
}
```

### Option Choice Parse Options

Parse options can be included in the option choice text and/or stored in the `parseConfig` field of the OptionChoice model.

#### Icons for Options

To add an icon to an option:

```
{{icon: checkIcon}} Yes
```

The `parseConfig` would contain:

```json
{
  "icon": "checkIcon"
}
```

#### "Other" Option with User Input

To create an "Other" option that allows user input:

```
{{icon: pencilIcon}} Other (please specify)
```

The `parseConfig` would contain:

```json
{
  "icon": "pencilIcon",
  "followup": true
}
```

When a user selects this option, they will be prompted to provide additional text input.

## Option Sorting

Options can be sorted using the `order` field in the OptionChoice model. Options will be displayed in ascending order based on this field.

## Option Descriptions

Options can have descriptions using the `description` field in the OptionChoice model. These descriptions can provide additional context or explanation for each option.

## Role-based Visibility

Questions and options can be conditionally shown or hidden based on user roles. This is implemented using the `parseConfig` field with either `hidden-role` or `applicableForRoles` properties.

## Combining Radio and Radio Icon Types

Instead of having separate `radio` and `radioIcon` input types, we now use the `radio` input type with parse options to specify icons:

```
{{icon: iconName}} Option Text
```

The icon information is stored in the `parseConfig` field of the OptionChoice model.
