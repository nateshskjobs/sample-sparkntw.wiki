Please find the SQL script for creating the table.<br/>
<pre>
create table m_profile 
	(id bigint not null auto_increment, 
	created_by varchar(255) not null, 
	created_date datetime not null, 
	modified_by varchar(255), 
	modified_date datetime, 
	about_me varchar(5000), 
	dob date not null, 
	display_name varchar(256) not null, 	
	ethinicity varchar(255), 
	gender char(1) not null, 
	height float, 
	location varchar(255) not null, 
	maritial_status varchar(255) not null, 
	occupation varchar(256), 
	picture longblob, 
	real_name varchar(256), 
	religion varchar(255), 
	primary key (id)) ;
</pre>
<br/>
I  had used MySQL for development.
