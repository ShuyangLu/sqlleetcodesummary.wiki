Welcome to the sqlleetcodesummary wiki!
# Easy 

## two tables:
### not in: 
    1084 sales analysis iii *
## join:
### left join: 
    175. combine two tables
    183. customers who never order
    1407. top travellers * ifnull must be outside the subquery for the final result

### self join: 
    181. employee earn more than manager
    584. find customer referee -- where two conditions
    603. consecutive available seats -- abs(c2.id-c1.id) = 1, distinct 
### inner join: 
    197. rising temperature  -- DateDiff(enddate,startdate)=1
    1571. warehouse manager -- sum unit multiple volumn -- two table join calculation

## single table group by
### having : 
    182. duplicate email
    1050. actor & director cooperate * having count(*)
### min : 
    511. game play analysis 1, get first login date group by id
### maxcount: 
    586. customer placing the largest number of orders -- order by count() desc limit 1
    619. biggest single number -- use subquery * max auto null 
### where condition:  
    595. big countries -- at least >=
    1141. past 30 days active users * Datediff('2019-07-27',activity_date) <30
    1148. article views 
    1527. patient with a condition -- regex like
### calculation:
    1173.immediate food delivery i -- round(subquery / total query)
    1211. queries quality and percentage * - round group by 
    1251. average selling price * sum(price*units)/ sum(units) group by id = average selling price
### window function
    1303. find the team size -- count partition by team
### group_concat
    1484. Group Sold Products By The Date -- count distinct!

## delete table:
### delete duplicate: 
    196.Delete duplicate email

## update table:
### case sex when 
    627. swap salary *
    1294. weather type in each country * case when where group by 


## three tables:
### subquery id search: 
    607 sales person *
### cross join:
    1280. students and examinations * -- 1. count(id) not count(1) because count(1) will count null, 2. group by cross join two table





    




