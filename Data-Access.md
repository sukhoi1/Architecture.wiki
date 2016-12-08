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