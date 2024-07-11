### Steps to Implement Contact Management with React Hooks and Local Storage

1. **Initialize State in App Component**:
   - Remove any static array data for contacts.
   - Use the `useState` hook to initialize an empty contacts array.
   ```javascript
   const [contacts, setContacts] = useState([]);
   ```

2. **Set Up State in AddContact Component**:
   - Define initial state for the form inputs (`name` and `email`).
   - Handle input changes and form submission.
   ```jsx
   import React from "react";

   class AddContact extends React.Component {
     state = {
       name: "",
       email: ""
     };

     add = (e) => {
       e.preventDefault();
       if (this.state.name === "" || this.state.email === "") {
         alert("All fields are mandatory");
         return;
       }
       this.props.addContactHandler(this.state);
       this.setState({ name: "", email: "" });
     };

     render() {
       return (
         <div className="ui main">
           <h2>Add Contact</h2>
           <form className="ui form" onSubmit={this.add}>
             <div className="field">
               <label>Name</label>
               <input
                 type="text"
                 name="name"
                 placeholder="Name"
                 value={this.state.name}
                 onChange={(e) => this.setState({ name: e.target.value })}
               />
             </div>
             <div className="field">
               <label>Email</label>
               <input
                 type="text"
                 name="email"
                 placeholder="Email"
                 value={this.state.email}
                 onChange={(e) => this.setState({ email: e.target.value })}
               />
             </div>
             <button className="ui button blue">Add</button>
           </form>
         </div>
       );
     }
   }

   export default AddContact;
   ```

3. **Define addContactHandler in App Component**:
   - Create a function in the parent component (`App.js`) to handle adding a new contact.
   - Pass this function as a prop to `AddContact`.
   ```javascript
   const addContactHandler = (contact) => {
     setContacts([...contacts, contact]);
   };
   ```

4. **Use Handler in AddContact Component**:
   - In the `AddContact` component, call `this.props.addContactHandler` in the form submission handler to pass the new contact data up to the parent component.
   ```jsx
   add = (e) => {
     e.preventDefault();
     this.props.addContactHandler(this.state);
     this.setState({ name: "", email: "" });
   };
   ```

5. **Persist Data with Local Storage**:
   - Use `useEffect` to store contacts in local storage whenever the contacts state changes.
   - Use another `useEffect` to retrieve contacts from local storage when the component mounts.
   ```javascript
   useEffect(() => {
     localStorage.setItem(LOCAL_STORAGE_KEY, JSON.stringify(contacts));
   }, [contacts]);

   useEffect(() => {
     const retrieveContacts = JSON.parse(localStorage.getItem(LOCAL_STORAGE_KEY));
     if (retrieveContacts) setContacts(retrieveContacts);
   }, []);
   ```

6. **Ensure State Updates Correctly**:
   - Always use `setContacts` to update the state. Never manipulate `contacts` directly.
   ```javascript
   setContacts([...contacts, contact]);
   ```

### Final `App.js`

Here’s how the final `App.js` would look:

```javascript
import React, { useState, useEffect } from "react";
import "./App.css";
import Header from "./Header";
import AddContact from "./AddContact";
import ContactList from "./ContactList";
import { v4 as uuidv4 } from "uuid";

function App() {
  const LOCAL_STORAGE_KEY = "contacts";
  const [contacts, setContacts] = useState([]);

  const addContactHandler = (contact) => {
    const newContact = { id: uuidv4(), ...contact };
    setContacts([...contacts, newContact]);
  };

  useEffect(() => {
    const retrieveContacts = JSON.parse(localStorage.getItem(LOCAL_STORAGE_KEY));
    if (retrieveContacts) setContacts(retrieveContacts);
  }, []);

  useEffect(() => {
    localStorage.setItem(LOCAL_STORAGE_KEY, JSON.stringify(contacts));
  }, [contacts]);

  return (
    <div className="ui container">
      <Header />
      <AddContact addContactHandler={addContactHandler} />
      <ContactList contacts={contacts} />
    </div>
  );
}

export default App;
```

### Explanation

- **State Initialization**: The `useState` hook initializes the `contacts` array.
- **AddContact Component**: Manages form inputs and passes new contact data up to the parent component.
- **addContactHandler**: Adds a new contact to the `contacts` array.
- **State Management**: Always use `setContacts` to update the state.
- **Local Storage**: Two `useEffect` hooks manage storing and retrieving the `contacts` array in local storage, ensuring data persistence across page refreshes.