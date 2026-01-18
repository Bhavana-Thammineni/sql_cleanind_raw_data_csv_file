# sql_cleanind_raw_data_csv_file
#adding the data set to form the browse option
select*from data ;
desc data;
select distinct quantity from data;
set sql_safe_updates=0;
update data set quantity = 1 where quantity = "one";
update data set quantity = 2 where quantity = "two";
update data set quantity = 10 where quantity = "one0";

alter table data modify column quantity int;

alter table data add column grade char(1) after quantity;
select*from data;
update data set grade=(case
when quantity >= 7 then 'A'
when quantity >= 5 then 'b'
when quantity >= 3 then 'c'
else "d"
end);

update data set order_date = date_format(str_to_date(order_date,'%m/%d/%Y'),'%Y-%m-%d');
UPDATE data
SET order_date = DATE_FORMAT(
    STR_TO_DATE(order_date, '%m/%d/%Y'),
    '%Y-%m-%d'
);

Select*from data order by Sale_ID asc;
