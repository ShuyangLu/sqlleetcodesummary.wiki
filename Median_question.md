having, self join with condition, consecutive time, topN, common relationship

# one table:
## subquery: 
176. second highest salary -- where salary < (selectc max(salary) from employee)
1321. restaurant growth -- ** 3 window function over(order by visited_on rows between 6 preceding and current row) / first get group by total
1398. customers who bought products A and B but not C -- * method 1: customer id in and in and not in / method 2 having sum()>=0 and sum()>=0 and sum()=0
## function:
177. Nth highest salary * -- create function / desc order by limit N,1 
## window:
178. rank scores -- * dense_rank(),`rank`
180. three consecutive numbers -- * method 1: diff = row_number() over (oder by id) - row_number() over (partition by numb order by id) as diff group by num,diff having count(*) >=3
method 2: record all last one -- lag(num,1) over (order by id) as last1, lag(num,2) over (order by id) last2 where t.num = t.last1 = t.last2
184. department highest salary -- dense_rank(), subquery
550. game play analysis iv -- method1. first_value partition as first_date, lead(event_date,1) as next_date, datediff
method 2: Date(min(event_date)+1) 
626. exchange seats -- * id%2 rownumber() over (order by if(id%2=0,id-1,id+1)) -- id must all be consecutive
if id not consecutive, select id, case when id%2=0 then lag(student,1,student) over (order by id range between 1 precedding and current row)
when id%2= 1then lead(student,1,student) over (order by id range between current row and 1 following) end student from seat 
1112. highest grade for each student -- row number order by grade desc, course_id
1126. active business -- * where occur>avg group by id having count(distinct event_type)>=2
1164. product price at a given date -- * row_number() order by date desc find the nearest date price change of 2019-08-16
1285. find the start and end number of continuous ranges -- * log_id- rank() over(order by log_id) as diff -- group by diff get different group
1308. running total for difference genders -- cumsum by gender and day
1831. maximum transaction each day -- top N -- dense rank partition by date_format(day,'%Y-%m-%d') order by amount desc
1709. biggest window between visits -- datediff lead(visit_date,1,'2021-01-01')
## calculation:
1393. capital gain/loss -- sum(if condition)
1445. apples and oranges -- sum(if condition)
1867. orders with maximum quantity above average -- understand the question meaning, maxquatity > max(total avg quantity)
## pivot:
1783. grand slam titles -- union all unpivot, select count group by
## recursive:
1613. find the missing ids -- create recursive table

## self join:
570. managers with at least 5 direct deports -- self join + group by having count
1440. evaluate boolean expression -- * case when left join
1459. rectangles area -- * cross join, p1.id<p2.id and condition
1951. get common followers -- ** count() join on p1.id<p2.id and r1.follower_id = r2.follower_id group by p1.id, p2.id
1949. strong friendship -- ** union all, having pair, lock one id left join matching having to lock2 id, get common friend
1699. number of calls between two persons -- * union all fromid, toid switch
1747. leetflex banned accounts -- self join find login logout common device

## tree:
608. tree node -- * method 1: self_join + nest if -- if(a.p_id is null,'Root',if(b.p_id is null,'Leaf','Inner'))
method 2: when id in (select p_id from tree) then 'Inner'
1270. all people report to the given manager -- * union tree structure / self join

# two table:
## left join:
580. count student number in departments -- ifnull(count) left join 
1045. customers who bought all products -- group by having count
1158. market analysis I -- * where and on difference -- left join on two condition not filter remove records, select user_id as buyer_id
1341. movie rating -- ** max(count) - order by count(*) desc limit 1
1501. countries you can safely invest in -- * speed up -- union three cte total
1988. find cutoff score for each school -- left join on schools.capacity >= exam.student_count
## window function:
1077. project employees III -- * rank partition by project order by experience year left join
1532. the most recent three orders -- * group by order by  
1549. the most recent orders for each product -- dense rank
1596. the most frequently ordered products for each customer -- * rank() over (partition by orders order by count(product_id) desc) order by condition 
## union:
1264. page recommendations -- union get all friends, remove page from userid=1
## consecutive day:
1454. active users -- ** first group by remove duplicate, then date_sub(login_date,interval rn day) group by 

