# one table:
## subquery: 
176. second highest salary -- where salary < (selectc max(salary) from employee)
## function:
177. Nth highest salary * -- create function / desc order by limit N,1 
## window:
178. rank scores -- * dense_rank(),`rank`
180. three consecutive numbers -- * method 1: diff = row_number() over (oder by id) - row_number() over (partition by numb order by id) as diff group by num,diff having count(*) >=3
method 2: record all last one -- lag(num,1) over (order by id) as last1, lag(num,2) over (order by id) last2 where t.num = t.last1 = t.last2
184. department highest salary -- dense_rank(), subquery
550. game play analysis iv -- method1. first_value partition as first_date, lead(event_date,1) as next_date, datediff
method 2: Date(min(event_date)+1) 
## self join:
570. managers with at least 5 direct deports -- self join + group by having count
## tree:
608. tree node -- * method 1: self_join + nest if -- if(a.p_id is null,'Root',if(b.p_id is null,'Leaf','Inner'))
method 2: when id in (select p_id from tree) then 'Inner'

# two table:
## left join:
580. count student number in departments -- ifnull(count) left join 