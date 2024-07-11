To implement routing in your Contact Management App using React Router, follow these steps:

### Steps

1. **Install React Router**:
   First, you need to install the `react-router-dom` package if you haven't already.
   ```bash
   npm install react-router-dom
   ```

2. **Set Up Router in App Component**:
   - Import necessary components from `react-router-dom`.
   - Define the routes for adding and listing contacts.
   ```jsx
   import React, { useState, useEffect } from "react";
   import { BrowserRouter as Router, Route, Routes } from "react-router-dom";
   import "./App.css";
   import Header from "./Header";
   import AddContact from "./AddContact";
   import ContactList from "./ContactList";

   function App() {
     const LOCAL_STORAGE_KEY = "contacts";
     const [contacts, setContacts] = useState([]);

     const addContactHandler = (contact) => {
       setContacts([...contacts, contact]);
     };

     const removeContactHandler = (id) => {
       const newContactList = contacts.filter((contact) => contact.id !== id);
       setContacts(newContactList);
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
         <Router>
           <Header />
           <Routes>
             <Route path="/add" element={<AddContact addContactHandler={addContactHandler} />} />
             <Route path="/list" element={<ContactList contacts={contacts} getContactId={removeContactHandler} />} />
           </Routes>
         </Router>
       </div>
     );
   }

   export default App;
   ```

3. **Update AddContact Component**:
   - Ensure the component handles the form submission and uses the passed `addContactHandler`.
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

4. **Update ContactList Component**:
   - Ensure it receives the list of contacts and the delete handler function as props.
   ```jsx
   import React from "react";
   import ContactCard from "./ContactCard";

   const ContactList = (props) => {
     const deleteContactHandler = (id) => {
       props.getContactId(id);
     };

     const renderContactList = props.contacts.map((contact) => {
       return <ContactCard contact={contact} clickHandler={deleteContactHandler} key={contact.id} />;
     });

     return <div className="ui celled list">{renderContactList}</div>;
   };

   export default ContactList;
   ```

5. **Update ContactCard Component**:
   - Ensure it uses the delete handler function when the delete icon is clicked.
   ```jsx
   import React from "react";
   import user from "../images/user.png";

   const ContactCard = (props) => {
     const { id, name, email } = props.contact;

     return (
       <div className="item">
         <img className="ui avatar image" src={user} alt="user" />
         <div className="content">
           <div className="header">{name}</div>
           <div>{email}</div>
         </div>
         <i
           className="trash alternate outline icon"
           style={{ color: "red", marginTop: "7px" }}
           onClick={() => props.clickHandler(id)}
         ></i>
       </div>
     );
   };

   export default ContactCard;
   ```

With these steps, your Contact Management App should be able to add and list contacts with routes `/add` and `/list`. The use of `react-router-dom` allows navigation between these components, and the state is maintained and persisted using `useState` and `useEffect` hooks.