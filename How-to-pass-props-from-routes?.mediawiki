### How to pass addContactHandler prop of AddContact component in router of App.js? 
     # in app.js 
     <Router>
       <Routes>
          <Route path="/add" element={<AddContact addContactHandler={addContactHandler}/>}/> 
        />
     </Router>

### When we go to AddContact from ContactList after click on Add button it is saving values to local storage, thats right but it has to redirect to ContactList page, but there is problem with this approach, problem is this
- what happens when you actually add a component a component inside the component and react internally uses react.create_element inorder to create react component but what happens when you pass it inside a anonymus function so each time when we visit the route or url then each time the anonymous function will get executed and each time we will be creating the create element that is actually going to do a performance issue  because we just want to update the component which is created once we don't want to recreate the component every time so that's why we are not going to use this approach to pass the props 
       <Route path="/" exact component={
            <ContactList 
              contacts={contacts} 
              getContactId={removeContactHandler}/>
            } 
          />

instead of this there is an another prop which is the render and we are going to use the render in the route, so look what i mean here   
So instead of adding a component, i am adding another prop called render prop, syntax will be bit wired but you will be get used to it.
          <Route path="/" exact 
            render={(props) => {
            <ContactList 
              {...props}
              contacts={contacts} 
              getContactId={removeContactHandler}/>
            } 
          />
So this is the correct way to pass props in route


This perfomance issue is addressed, but we still not achieved our main goal
when we click on add it adds our data is local storage but at the same time i want it to be back to my ContactList page so, what we are going to do is add a programmatically route the route will happen programmatically when some event is triggered the route will happen 

// go to AddContact.js

### this.props.history.push("/") => Programatically navigation from one component to other component
 # add = (e) => {
    e.preventDefault();
    if (this.state.name === "" || this.state.email === "") {
      alert("All the fields are mandatory");
      return;
    }
    // Pass form field values to addContactHandler to add to contacts list
    this.props.addContactHandler(this.state);
    // Clear the field values after submit
    this.setState({ name: "", email: "" });
    // this.props.history.path("/");
  }



