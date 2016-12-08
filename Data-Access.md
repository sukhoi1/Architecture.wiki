### Data Access

* ORM - conversion of data from RDBMS (NHibernate, EF, LinqToSQL);
* Your own component: a database that not purely relational (noSQL) ADO.NET;
Check

Session as a part of data access layer;

EF approaches:
* Model First - Entity Designer, design db abd object model at the same time;
* Code First - POCO (plain old CLR objects) + code first generatior;
* Database First - edmx file;

| Approach      | MF | CF | DbF |
| ------------- |:--:|:--:|:---:|
| Has Data      | -  | -  | +   |

EF DbContext - is an abstraction over database that manages data querying;

* UnitOfWork - groups changes and persists them back to db in a single transaction; coordinates repositories in a single class;
* Repository - an abstraction layer between DAL and BL, abstracting from data storage;
* Generaic Repo
* Factory
* Abstract Factory

ADO.NET: Repo, UoW, Specification, State, etc. [Exam MVC, p. 6]