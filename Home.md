1.
List the films where the yr is 1962 [Show id, title]
SELECT id, title
 FROM movie
 WHERE yr=1962

2.
SELECT yr 
 FROM movie
 WHERE title ='Citizen Kane'

3.
select id , title,yr 
from movie 
where title like '%Star Trek%' order by yr

4.
select id from 
actor where name = 'Glenn Close'

5.
select id from 
movie where title = 'Casablanca'

6.
select name from 
actor a join casting c
on a.id = c.actorid
where c.movieid = 11768  

7.
select name from 
actor a join casting c
on a.id = c.actorid
where c.movieid in (select id from 
movie where title = 'Alien')

8.
select title from 
movie m join casting c
on m.id = c.movieid
where c.actorid in (select id from 
actor where name = 'Harrison Ford')

9.
select title from 
movie m join casting c
on m.id = c.movieid
where c.actorid in (select id from 
actor where name = 'Harrison Ford') and c.ord <> 1


10.
select m.title, a.name from 
movie m, casting c, actor a
where m.id = c.movieid and
a.id = c.actorid and m.yr = 1962 and c.ord = 1

11.
select m.yr, count(m.title) as total_movies  from 
movie m, casting c, actor a
where m.id = c.movieid and
a.id = c.actorid and a.name = 'John Travolta' 
group by a.id, m.yr 
having count(m.title) > 2

12.


13.
select a.name from 
movie m, casting c, actor a
where m.id = c.movieid and
a.id = c.actorid and c.ord = 1
group by a.name
having count(c.ord) >= 30 




