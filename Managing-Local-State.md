# The Low Down
* State is managed by [Redux](https://react-redux.js.org/)
* State is persisted by [Redux-Persist](https://github.com/rt2zz/redux-persist)
* [Redux-Sagas](https://redux-saga.js.org/docs/introduction/BeginnerTutorial.html) handles asynchronous calls to the database. 

It is important for you to understand how state works. Learn from the resources linked to above, and poke around in the project to learn how Walkertreker has implemented Redux state management. A few notes:
* The Redux Action Types are located in `walkertreker/arc/constants/actionTypes.js`
* The Redux Reducers are located in `walkertreker/src/store/reducers`
* The Redux Sagas are located in `walkertreker/src/sagas.js`
* The Redux Store and persistor are located in `walkertreker/src/store/index.js`

# Tools to Manage Local State
### An In-Depth Look At `walkertreker/src/store/index.js`


