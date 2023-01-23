Welcome to the sqlleetcodesummary wiki!
# Easy 

## two tables:
### not in: 
    1084 sales analysis iii * 2nd 4min √
## join:
### left join: 
    175. combine two tables
    183. customers who never order
    1407. top travellers * ifnull must be outside the subquery for the final result  2nd 1min50s √
    1587. Bank Account Summary II -- left join then group by having  2nd 1min11 √
    1607. Sellers With No Sales * -- left join add date information  2nd 1min24s √
### self join: 
    181. employee earn more than manager
    584. find customer referee -- where two conditions
    603. consecutive available seats -- abs(c2.id-c1.id) = 1, distinct 
    1731. the number of employees which reports to -- e1 e2  2nd 1min47s X
### inner join: 
    197. rising temperature  -- DateDiff(enddate,startdate)=1
    1571. warehouse manager -- sum unit multiple volumn -- two table join calculation  2nd 2min46s √

## single table group by
### having : 
    182. duplicate email
    1050. actor & director cooperate * having count(*)  2nd 2min √
### two group by:
    1693. daily leads and partners -- group by two condition  2nd 53s √
    1741. find total time spent by each employee  2nd 1min7s √
### min : 
    511. game play analysis 1, get first login date group by id
### maxcount: 
    586. customer placing the largest number of orders -- order by count() desc limit 1
    619. biggest single number -- use subquery * max auto null 
### where condition:  
    595. big countries -- at least >=
    1141. past 30 days active users * Datediff('2019-07-27',activity_date) <30 2nd 2min X
    1148. article views  2nd 1min √
    1527. patient with a condition -- regex like  2nd 1min4s √  
    1581. customer who visit but no transactions * 2nd 5min X
    1729. find followers count -- count distinct follower  2nd 47s √
    1757. recyable and low fat  2nd 38s √
    1890. year(stamp) = 2020  2nd 1min43s X
### calculation:
    1173.immediate food delivery i -- round(subquery / total query)  2nd 3min39s √
    1211. queries quality and percentage * - round group by 2nd 2min √
    1251. average selling price * sum(price*units)/ sum(units) group by id = average selling price 2nd 2min48s √
    1633. Percentage of Users Attended a Contest * count()/count(*) from .. group by..  2nd 1min50s √
    1873. bonus -- odd number + if, odd number = id%2 = 1 or MOD(employee_id,2)!=0  2nd 1min26s √
### window function
    1303. find the team size -- count partition by team 2nd 1min √
### group_concat
    1484. Group Sold Products By The Date -- count distinct!  2nd 1min11s √
    1667. fixed name in a table -- concat(a,b,c) -- upper(substring(name, start,end))  2nd 55s √

## union
### long table, wid table transfer -- 
    1795. rerange products table  2nd 1min X
    1965. employees with missing information -- left join union 2nd 1min50s √

## delete table:
### delete duplicate: 
    196.Delete duplicate email

## update table:
### case sex when 
    627. swap salary *  2nd 1min √
    1294. weather type in each country * case when where group by 2nd 4min √



## three tables:
### subquery id search: 
    607 sales person *
### cross join:
    1280. students and examinations * -- 1. count(id) not count(1) because count(1) will count null, 2. group by cross join two table 2nd 6min √

# second round fail:
    197. rising temperature  3rd 1min18s √ self join
    603. consecutive seat  3rd 1min √ self join, distinct
    607. sale person not in id  3rd 1min √ where id not in () subquery
    619. biggest single number --first get single number then get max  3rd 1min20s √ subquery first get single 
    1050. group by two condition, not use window function  3rd 55s √ group by two condition
    1084. filter all not in, then join  join, 3rd having 1min35s X join, group by having max() min()
    1141. datediff from 0-30  3rd 2min24 X datesub >,2019-0727 <=
    1173. speed up, only use sum with condition  3rd 1min28s √
    1211. speed up round, avg  3rd 1min42s √
    1251. speed up, join two condition group by  3rd 1min25 X purchase date between start and end
    1280. speed up, cross join count can return 0  ****** 3rd 5mins X cross join leftjoin on two condition
    1294. speed up, avg groupby date_format(day,'%Y%m') = 201911 3rd 2min18s X <= cte
    1571. speed up, sum() 3rd 1min7s √ 
    1581. visit_id not in select group by 3rd 2min13s X not in subquery
    1731. self join 3rd 1min24s √
    1795. where price is not null 3rd 1min02s √
    1890. year(time_stamp) = 2020  3rd 1min23s X max(time_stamp)

# third round fail:
    1084. in can not exclude 2 sold in spring and fall, first join than group having works 4th 1min23s X
    1141. 4th 2min √
    1251. 4th 1min41s √ round
    1280. 4th 1min24s √
    1294. 4th 2min34s √ day_format
    1581. 4th 1min37s X
    1890. 4th 39s √

# all fourth round:
    584. X -- not join, directly use where 
    586. order by count() limit 1
    607. speed up 3 mins
    1084. only sold in 2019 spring, left join group by product_id having min >0101 and max <=0331
    1141. write where date before group by and (] date
    1280. speed up 2min28s
    1294. speed up 3min15s
    1407. speed up 3min08s, not need subquery
    1587. having sum(), not use subquery where
    END







    




