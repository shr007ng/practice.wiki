Query to view last record added to the table?
	Select * from (select * from employees order by rownum desc) where rownum<2;
	
How to display employee records who gets more salary than the average salary in the department?
	Select * from employee where salary>(select avg(salary) from dept, employee where dept.deptno = employee.deptno;

To find current date and time in oracle.
	SELECT TO_CHAR (SYSDATE, 'MM-DD-YYYY HH24:MI:SS') "Current_Date"  FROM DUAL.

convert date to char in oracle
	SELECT to_char( to_date('11-01-2012', 'DD-MM-YYYY') , 'YYYY-MM-DD') FROM dual;

second max salary
	SELECT max(salary) FROM Employee WHERE salary NOT IN (SELECT max(salary) FROM Employee)
	SELECT max(salary) FROM Employee WHERE salary < (SELECT max(salary) FROM Employee);
SELECT name, salary FROM #Employee e1 WHERE 3-1 = (SELECT COUNT(DISTINCT salary) FROM #Employee e2 WHERE e2.salary > e1.salary)

SELECT DISTINCT (a.sal) FROM EMP A WHERE &N = (SELECT COUNT (DISTINCT (b.sal)) FROM EMP B WHERE a.sal < = b.sal);


http://www.java67.com/2013/04/10-frequently-asked-sql-query-interview-questions-answers-database.html
http://www.folkstalk.com/2011/12/sql-queries-interview-questions-oracle.html
http://www.geekinterview.com/question_details/35615
http://www.geekinterview.com/question_details/34445




http://career.guru99.com/top-50-oracle-interview-questions-and-answers/
http://www.geekinterview.com/Interview-Questions/Oracle/Basics
DDL
DML

##### Data types #####
BLOB
CLOB
RAW
Varchar and Varchar 2 difference
Temporal Data Types
	Oracle provides following temporal data types:
		
		Date Data Type – Different formats of Dates
		TimeStamp Data Type – Different formats of Time Stamp
		Interval Data Type – Interval between dates and time

VArray

##### different Oracle Database objects? ##### 

There are different data objects in Oracle –

Tables – set of elements organized in vertical and horizontal
Views  – Virtual table derived from one or more tables
Indexes – Performance tuning method for processing the records
Synonyms – Alias name for tables
Sequences – Multiple users generate unique numbers
Tablespaces – Logical storage unit in Oracle

##### Joins #####


##### Indexes #####



What is USING Clause?

##### Functions #####
NVL
Coalesce
Months_between
lead
rank
===================================
##### Aggregate Functions #####
===================================
Aggregate function is a function where values of multiple rows or records are joined together to get a single value output. Common aggregate functions are –

Average
Count
Sum
===================================
##### SubQuery #####
===================================
Sub Query is also called as Nested Query or Inner Query which is used to get data from multiple tables. A sub query is added in the where clause of the main query.

There are two different types of subqueries:

Correlated sub query
A Correlated sub query cannot be as independent query but can reference column in a table listed in the from list of the outer query.

Non-Correlated subquery
This can be evaluated as if it were an independent query. Results of the sub query are submitted to the main query or parent query.
#####################################
Difference between Translate and Replace

Nested Table?
Merge?
What is key preserved table?
	- A table is set to be key preserved table if every key of the table can also be the key of the result of the join. It guarantees to return only one copy of each row from the base table.
With Check?
Group By?
How do we create privileges in Oracle?
Difference between rename and alias?

##### Views #####

Cursor Variable and its attributes :

##### SET Operators #####
SET operators are used with two or more queries and those operators are Union, Union All, Intersect and Minus.

##### Constraints ######

##### Integrity Constraints ######

How do we display rows from the table without duplicates?
	- Duplicate rows can be removed by using the keyword DISTINCT in the select statement.

How can we delete duplicate rows in a table?
	- Duplicate rows in the table can be deleted by using ROWID.
	
Can we store pictures in the database and if so, how it can be done?
	- Yes, we can store pictures in the database by Long Raw Data type. This datatype is used to store binary data for 2 gigabytes of length. But the table can have only on Long Raw data type.
	
What is hash cluster?
	- Hash Cluster is a technique used to store the table for faster retrieval. Apply hash value on the table to retrieve the rows from the table.
	- Hash cluster is one of the techniques to store the table in a hash cluster to improve the performance of data retrieval .we apply hash function on the table row’s cluster key value and store in the hash cluster. All rows with the same hash key value are stores together on disk.key value is same like key of index cluster ,for data retrieval Oracle applies the hash function to the row's cluster key value

What is difference between SUBSTR and INSTR?

IN, OUT and INOUT are the modes of parameters that can be passed to a procedure.		

Bulk Copy or BCP?

Oracle reports are used to make business enable to provide information of all level within or outside in secure way. REP file and RDF file extensions are used by oracle report.

SAVE POINTS are used to divide a transaction into smaller parts. It enables rolling back part of a transaction. Maximum of five save points are allowed. Whenever we encounter error we can rollback from the point where we set our SAVEPOINT.This is useful for multistage transaction and conditional transaction where commit and rollback depend on certain condition. 

to_ date function is used to convert string to a date function.
	Syntax :  to_date(string, format)
	Example:   to_date('2012/06/12', 'yyyy/mm/dd')  It will return June 12, 2012

Snapshots are read-only copies of a master table located on a remote node which is periodically refreshed to reflect changes made to the master table.

Difference between IS and AS?

What is the purpose of Mviews? Outline the difference between refresh types? How to refresh the MView?



begin
FOR j IN
(SELECT trim(regexp_substr('-5001,-5002,-5003,-5004,-5005,-5006,-5007,-5008,-5009,-5010', '[^,]+', 1, LEVEL)) v
FROM dual
 CONNECT BY LEVEL <= regexp_count('-5001,-5002,-5003,-5004,-5005,-5006,-5007,-5008,-5009,-5010', ',')+1
)
 LOOP
    FOR i IN
    (SELECT trim(regexp_substr('30,8,31,9,56,6,13,51,3,5,52,53,11,55,10', '[^,]+', 1, LEVEL)) l
    FROM dual
     CONNECT BY LEVEL <= regexp_count('30,8,31,9,56,6,13,51,3,5,52,53,11,55,10', ',')+1
    )
     LOOP
    dbms_output.put_line(j.v || '      '|| i.l);
    INSERT INTO subscription(contactid , subscriptionid ,languageid,marketcap,productcode ,currencyid ,documenttypeid ,companyid ,sectorid,statusid ,deliverymethodid ,COPIES,EMAILADDRESSFLAG,
    lastupdateddate, regionid ,periodicalid ,EMAILLINKORATTACHMENT ,keyreports , analystid ,firstfield )
    select j.v,(subscription_seq.nextval),111,'',i.l,'',-1,'','',2,1,1,1,SYSDATE,-1,'','L',0,'','cmd_product' from dual;

    END LOOP;
 END LOOP;
end;
/ 

select 1 tagtypeid, productid tagid, productname ta

gname from product 
			union  select 3 tagtypeid, documenttypeid tagid, documenttypename tagname from documenttype 
			union select 2,1,'Email' from dual 
			union select 2,2,'Post' from dual 
			union (select 4 tagtypeid, regionid tagid, regionname || case when isactive != '1' then '[Inactive]' else '' end as tagname from region order by country_ind asc, isactive desc, regionname asc) order by 1,3,2";



