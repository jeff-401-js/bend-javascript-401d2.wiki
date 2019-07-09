**React Forms Definition:** React offers a stateful, reactive approach to building forms. Unlike other DOM elements, HTML form elements work differently in React. The form data, for instance, is usually handled by the component rather than the DOM, and is usually implemented using controlled components.

**Features**

Each input element gets a component of its own, which we call dumb components. The container component is responsible for maintaining the state. The difference is, we're using a callback function to handle form events and then using the container’s state to store the form data. This gives your component better control over the form control elements and the form data.

**Structuring a Form**

React's composition model lets you organize your React components into smaller reusable code. Each component exists as an independent functional unit and an hierarchy of components can be used to represent a specific feature. This structure works particularly well with forms. You can create custom components for <input>, <textarea>, <select>, etc. and reuse them to compose a FormContainer component.

**Form Actions**

Since the FormContainer component maintains the state, the form action methods will go there.

The handleClearForm method will clear the state and set it back to its initial values.

The line e.preventDefault() prevents the page from being refreshed on form submission, which is the default form behavior.

The handleFormSubmit() method takes care of making AJAX requests to the server. The data that needs to be sent is available at this.state.newUser. There are many libraries that you can use to make AJAX calls. I am going to use fetch here.

**Dumb Componenents**

* The <Input /> component displays a one-line input field. The input type could be either text or number.

* The <Select /> component displays a list of drop-down items. Usually, there will be a placeholder text or a default value for the drop-down.

* Checkboxes might appear a bit more complicated because arrays are involved. But both <CheckBox> and <Select> are similar in terms of props.

* The <textarea /> element 

* the <Button /> component fairly simple and easy. 