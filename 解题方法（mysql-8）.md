### 1. 查询" 01 "课程比" 02 "课程成绩高的学生的信息及课程分数

```
SELECT st1.* , t3.score1, t3.score2 from Student st1 inner join (SELECT t1.SId as SId, t1.score as score1, t2.score as score2 FROM SC t1, SC t2 where t1.CId='01' and t2.CId='02' and t1.SId = t2.SId and t1.score>t2.score) t3 on st1.SId=t3.SId;
```

### 2. 查询同时存在" 01 "课程和" 02 "课程的学生信息  
```
SELECT Student.*, t.t1score, t.t2score FROM Student INNER JOIN (SELECT t1.sid, t1.score AS t1score, t2.score AS t2score FROM SC t1, SC t2 WHERE t1.SId = t2.SId AND t1.CId = '01' AND t2.CId = '02') t ON t.SId = Student.SId;
```
### 3. 查询存在" 01 "课程但可能不存在" 02 "课程的情况(不存在时显示为 null )  
```
SELECT t1.sid, t1.score AS '01', t2.score AS '02' FROM (SELECT sid, score, CId FROM SC WHERE CId = 1) t1 LEFT JOIN (SELECT sid, score, CId FROM SC WHERE CId = 2) t2 ON t1.sid = t2.sid;
```
### 4. 查询不存在" 01 "课程但存在" 02 "课程的情况  
```
SELECT Student.* FROM Student INNER JOIN (SELECT t1.sid FROM SC t1 WHERE t1.sid NOT IN (SELECT t2.sid FROM SC t2 WHERE t2.cid = '01') AND t1.cid = '02') t ON Student.sid = t.sid;
```
### 5. 查询平均成绩大于等于 60 分的同学的学生编号和学生姓名和平均成绩
```
解法1：
select sc.sid, st.sname, avg(sc.score) from SC sc, Student st where sc.sid=st.sid group by sc.sid having avg(sc.score)>60;
解法2：
select Student.Sid, Student.sname, t.avg_score from Student inner join (select Sid, avg(score) as avg_score from SC group by sid) t on t.sid = Student.sid where t.avg_score>60;
```
### 6. 查询在 SC 表存在成绩的学生信息
```
解法1：
select st.* from Student st, SC sc where sc.sid=st.sid group by st.sid;
解法2：
select distinct st.* from Student st Join SC sc on st.sid=sc.sid;
```
### 7. 查询所有同学的学生编号、学生姓名、选课总数、所有课程的总成绩(没成绩的显示为 null)
```
select st.*, count(sc.cid) as total_course, sum(sc.score) as total_score from Student st left Join SC sc on st.sid=sc.sid group by st.sid;
```
### 8. 查有成绩的学生信息 (同题6)
### 9. 查询「李」姓老师的数量
```
select count(t.tname) from Teacher t where t.tname like "李%";
```
### 10. 查询学过「王五」老师授课的同学的信息
```
select st.* from SC sc, Student st, Teacher t, Course.c where t.tid=c.tid and c.cid=sc.cid and sc.sid=st.sid and t.tname='王五';
```
### 11. 查询没有学全所有课程的同学的信息
```
SELECT st.* FROM Student st WHERE st.sid NOT IN (SELECT sc.sid FROM SC sc GROUP BY sc.sid HAVING COUNT(sc.cid = (SELECT COUNT(DISTINCT c.cid) FROM Course c))
```
### 12. 查询至少有一门课与学号为" 01 "的同学所学相同的同学的信息
```
SELECT distinct st.* FROM Student st, SC sc WHERE sc.sid = st.sid and sc.cid IN (SELECT sc.cid FROM SC sc WHERE sc.sid='02');
```
### 13. 查询和" 01 "号的同学学习的课程 完全相同的其他同学的信息
上半部分是把选课数少于他的过滤，下半部分是有和他重合且包含的部分去除。
```
SELECT * FROM Student WHERE sid NOT IN(
SELECT t1.sid FROM (SELECT t1.sid,t2.score FROM (SELECT t1.sid,t2.cid FROM Student t1,(SELECT cid FROM SC WHERE sid = '01') t2) t1 LEFT JOIN SC t2 ON t1.sid = t2.sid AND t1.cid = t2.cid) t1 WHERE t1.score IS NULL
) AND sid NOT IN(
SELECT t1.t2_sid 'sid' FROM (SELECT t1.sid 't1_sid',t2.sid 't2_sid',t2.score FROM (SELECT t1.sid,t2.cid FROM Student t1,(SELECT cid FROM SC WHERE sid = '01') t2) t1 RIGHT JOIN `SC` t2 ON t1.sid = t2.sid AND t1.cid = t2.cid) t1 WHERE t1.t1_sid IS NULL
);
```
### 14. 查询没学过"王五"老师讲授的任一门课程的学生姓名
```
SELECT st.* FROM Student st WHERE st.sid not in (SELECT sc.Sid from SC sc where sc.cid in (SELECT c.cid from Course c, Teacher t WHERE t.tid=c.tid and t.tname like '王五') group by sc.sid);
```
### 15. 查询两门及其以上不及格课程的同学的学号，姓名及其平均成绩 (应该还有更方便的方法)
```
SELECT st.sid, st.sname, avg(sc.score) 
FROM Student st, SC sc 
WHERE st.sid IN (SELECT sc.sid as sid FROM SC sc WHERE sc.score<60 GROUP BY sid HAVING count(sid)>=2) 
and st.sid= sc.sid
group by st.sid, st.sname;
```
### 16. 检索" 01 "课程分数小于 60，按分数降序排列的学生信息
```
SELECT st.*, sc.score
FROM Student st, SC sc
WHERE sc.sid = st.sid
AND sc.cid='01'
AND sc.score<60
ORDER BY sc.score;
```
### 17. 按平均成绩从高到低显示所有学生的所有课程的成绩以及平均成绩
```
SELECT sc.sid, sc.score, sc.cid, avg(sc.score) over (Partition by sc.sid) as avg_score
FROM SC sc
ORDER BY avg_score DESC;
```
### 18. 查询各科成绩最高分、最低分和平均分：

以如下形式显示：课程 ID，课程 name，最高分，最低分，平均分，及格率

及格为>=60

要求输出课程号和选修人数，查询结果按人数降序排列，若人数相同，按课程号升序排列
```
SELECT sc.cid, c.cname, max(sc.score), min(sc.score), avg(sc.score), count(sc.sid) as total_student, sum(case when sc.score >= 60 then 1 else 0 end)/count(sc.sid) as pass_stu
FROM SC sc, Course c
WHERE sc.cid = c.cid
GROUP BY sc.cid, c.cname
ORDER BY count(sc.sid) DESC, sc.cid ASC;
```
### 19. 按各科成绩进行排序，并显示排名， Score 重复时保留名次空缺
```
解法1:
SELECT sc.cid, sc.sid, sc.score, row_number() over (partition by sc.cid order by sc.score DESC) 
FROM SC sc;
解法2:
SELECT sc.SId,sc.CId ,case when @pre_parent_code=sc.CId then @curRank:=@curRank+1 when @pre_parent_code:=sc.CId then  @curRank:=1  end as 'rank', sc.score
from (select @curRank:=0,@pre_parent_code:='') as t ,SC sc
ORDER by sc.CId,sc.score desc;
```
### 20. 按各科成绩进行排序，并显示排名， Score 重复时合并名次
```
解法1:
SELECT sc.cid, sc.sid, sc.score, dense_rank() over (partition by sc.cid order by sc.score DESC) 
FROM SC sc;
解法2:
SELECT sc.SId,sc.CId ,case when @pre_parent_code=sc.CId then @curRank:=@curRank+1 when @pre_parent_code:=sc.CId then @curRank:=1  end as 'rank', sc.score
from (select @curRank:=0,@pre_parent_code:='') as t ,SC sc
ORDER by sc.CId,sc.score desc;
```
### 21. 查询学生的总成绩，并进行排名，总分重复时保留名次空缺
```
解法1:
SELECT sc.sid, sum(sc.score), row_number() over (order by sum(sc.score) DESC) as 'rank'
FROM SC sc
GROUP BY sc.sid;
解法2:
select t1.*,@currank:= @currank+1 as 'rank'
from (select sc.SId, sum(score)
from SC sc
GROUP BY sc.SId 
ORDER BY sum(score) desc) as t1,(select @currank:=0) as t;
```
### 22. 查询学生的总成绩，并进行排名，总分重复时不保留名次空缺
```
解法1:
SELECT sc.sid, sum(sc.score), dense_rank() over (order by sum(sc.score) DESC) as 'dense_rank'
FROM SC sc
GROUP BY sc.sid;
解法2:
SELECT t1.*, case when @postsumscore = t1.totalscore then @currank when @postsumscore:=t1.totalscore then @currank:= @currank +1 end as 'dense_rank' FROM
(SELECT SC.SId, SUM(SC.score) as totalscore FROM SC
GROUP BY SC.SId
ORDER BY SUM(SC.score)
DESC) as t1, (select @currank:=0, @postsumscore:=0) as t;
```
### 23. 统计各科成绩各分数段人数：课程编号，课程名称，[100-85]，[85-70]，[70-60]，[60-0] 及所占百分比
```
SELECT sc.cid, c.cname, sum(case when sc.score>=85 and sc.score<=100 then 1 else 0 end)/count(sc.sid) as '[100-85]',
sum(case when sc.score<85 and sc.score>=70 then 1 else 0 end)/count(sc.sid) as '[85-70]',
sum(case when sc.score<70 and sc.score>=60 then 1 else 0 end)/count(sc.sid) as '[60-70]',
sum(case when sc.score<60 then 1 else 0 end)/count(sc.sid) as '[0-60]'
FROM SC sc, Course c
WHERE sc.cid = c.cid
GROUP BY sc.cid, c.cname;
```
### 24. 查询各科成绩前三名的记录
```
解法1:
SELECT t.cid, t.sid, t.score, t.rownumber
FROM
(SELECT sc.cid, sc.sid, sc.score,row_number() over (partition by sc.cid order by sc.score DESC) as rownumber
FROM SC sc) t
Group By t.cid, t.sid, t.score
having t.rownumber<4;
解法2: 每一次循环看是否有超过3个大于sc.score，没有的话就取出，说明是前三大，有超过3个就扔掉。
SELECT *
FROM SC sc
WHERE (SELECT COUNT(*) FROM SC AS a WHERE
sc.CId = a.CId AND sc.score < a.score) < 3
ORDER BY CId ASC , sc.score DESC;
```
### 25. 查询每门课程被选修的学生数
```
SELECT sc.cid, count(sc.sid)
FROM SC sc
GROUP BY sc.cid;
```
### 26. 查询出只选修两门课程的学生学号和姓名
```
SELECT sc.sid, st.sname, count(sc.cid)
FROM SC sc, Student st
WHERE sc.sid = st.sid
GROUP BY sc.sid, st.sname
Having count(sc.cid) = 2
```
### 27. 查询男生、女生人数
```
SELECT st.ssex, count(st.sid)
FROM Student st
GROUP BY st.ssex
```
### 28. 查询名字中含有「风」字的学生信息
```
SELECT st.*
FROM Student st
WHERE st.sname LIKE '%风%';
```
### 29. 查询同名同性学生名单
```
SELECT a.*
FROM Student a, Student b
WHERE a.sname = b.sname
and a.ssex = b.ssex
and a.sid <> b.sid;
```
### 30. 查询 1990 年出生的学生名单
```
SELECT st.*
FROM Student st
WHERE year(st.sage) = '1990';
```
### 31. 查询每门课程的平均成绩，结果按平均成绩降序排列，平均成绩相同时，按课程编号升序排列
```
SELECT sc.cid, AVG(sc.score)
FROM SC sc
GROUP BY sc.cid
ORDER BY AVG(sc.score) DESC, sc.cid ASC
```
### 32. 查询平均成绩大于等于 85 的所有学生的学号、姓名和平均成绩
```
SELECT sc.sid, st.sname, AVG(sc.score)
FROM SC sc, Student st
WHERE sc.sid = st.sid
GROUP BY sc.sid, st.sname
HAVING AVG(sc.score)>=85
```
### 33. 查询课程名称为「数学」，且分数低于 60 的学生姓名和分数
```
SELECT st.sname, sc.score
FROM SC sc, Student st, Course c
WHERE c.cname = '数学'
AND sc.score < 60
AND c.cid = sc.cid
AND sc.sid = st.sid;
```
### 34. 查询所有学生的课程及分数情况（存在学生没成绩，没选课的情况）
```
SELECT st.*, sc.cid, sc.score
FROM Student st
LEFT JOIN SC sc
ON sc.sid = st.sid
```
### 35. 查询任何一门课程成绩在 70 分以上的学生姓名、课程名称和分数
```
SELECT st.sname, c.cname, sc.score
FROM Student st,
SC sc, Course c
WHERE st.sid = sc.sid
AND sc.cid = c.cid
AND sc.score > 70
```
### 36. 查询存在不及格的课程
```
SELECT sc.cid, count(sc.sid)
FROM SC sc
WHERE sc.score<60
GROUP BY sc.cid;
```
### 37. 查询课程编号为 01 且课程成绩在 80 分以上的学生的学号和姓名
```
SELECT st.sid, st.sname, sc.score
FROM SC sc, Student st
WHERE sc.cid='01'
AND sc.sid = st.sid
AND sc.score >= 80;
```
### 38. 求每门课程的学生人数(同题25)
### 39. 成绩不重复，查询选修「王五」老师所授课程的学生中，成绩最高的学生信息及其成绩
```
SELECT st.sid, st.sname, sc.score
FROM Student st, SC sc, Course c, Teacher t
WHERE st.sid = sc.sid
AND sc.cid = c.cid
AND c.tid = t.tid
AND t.tname = '王五'
ORDER BY sc.score DESC
```
### 40. 成绩有重复的情况下，查询选修「张三」老师所授课程的学生中，成绩最高的学生信息及其成绩
```
解法1:
select student.*,t1.score
from Student student INNER JOIN (select sc.SId,sc.score, case when @fontage=sc.score then @rank when @fontage:=sc.score then @rank:=@rank+1 end  as 'rank'
from Course course,Teacher teacher,SC sc,(select @fontage:=null,@rank:=0) as t
where course.CId=sc.CId
and course.TId=teacher.TId
and teacher.Tname='张三'
ORDER BY sc.score DESC) as t1 on student.SId=t1.SId
where t1.rank=1
解法2:
SELECT t.sid, t.sname, t.score, t.rn 
FROM (
SELECT st.sid as sid, st.sname as sname, sc.score as score, rank () over (order by sc.score DESC) as rn
FROM Student st, SC sc, Course c, Teacher t
WHERE st.sid = sc.sid
AND sc.cid = c.cid
AND c.tid = t.tid
AND t.tname = '张三') t
GROUP BY t.sid, t.sname, t.score
Having t.rn < 2;
```
### 41. 查询不同课程成绩相同的学生的学生编号、课程编号、学生成绩
```
SELECT st.sid, a.cid, a.score, b.cid, b.score
FROM Student st, SC a, SC b
WHERE st.sid = a.sid
AND st.sid = b.sid
AND a.score = b.score
AND a.cid <> b.cid;
```
### 42. 查询每门功成绩最好的前两名
```
解法1:
select * from SC t1 where (select count(*) from SC t2 where t1.cid=t2.cid and t1.score<t2.score order by t1.CId, t1.score) < 2;
解法2:
SELECT t.cid, t.sid, t.score, t.rownumber
FROM
(SELECT sc.cid, sc.sid, sc.score,row_number() over (partition by sc.cid order by sc.score DESC) as rownumber
FROM SC sc) t
Group By t.cid, t.sid, t.score
having t.rownumber<3;
```
### 43. 统计每门课程的学生选修人数（超过 5 人的课程才统计）
```
SELECT sc.cid, count(sc.sid)
FROM SC sc
GROUP BY sc.cid
Having count(sc.sid) > 5;
```
### 44. 检索至少选修两门课程的学生学号
```
SELECT sc.sid, count(sc.cid)
FROM SC sc
GROUP BY sc.sid
Having count(sc.cid) > 1;
```
### 45. 查询选修了全部课程的学生信息
```
SELECT st.sid, count(sc.cid)
FROM Student st, SC sc
where st.sid = sc.sid
group by st.sid
having count(sc.cid) = (SELECT count(c.cid)
FROM Course c)
```
### 46. 查询各学生的年龄，只按年份来算
```
select student.SId as 学生编号,student.Sname  as  学生姓名,
TIMESTAMPDIFF(YEAR,student.Sage,CURDATE()) as 学生年龄
from Student student
```
### 47. 按照出生日期来算，当前月日 < 出生年月的月日则，年龄减一 (同46题)
### 48. 查询本周过生日的学生
```
select * from Student student 
where YEARWEEK(student.Sage)=YEARWEEK(CURDATE())
```
### 49. 查询下周过生日的学生
```
select *
from Student student 
where YEARWEEK(student.Sage)=CONCAT(YEAR(CURDATE()),week(CURDATE())+1)
```
### 50. 查询本月过生日的学生
```
select *
from Student student 
where EXTRACT(YEAR_MONTH FROM student.Sage)=EXTRACT(YEAR_MONTH FROM CURDATE())

```
### 51. 查询下月过生日的学生
```
select *
from Student student 
where EXTRACT(YEAR_MONTH FROM student.Sage)=EXTRACT(YEAR_MONTH FROM DATE_ADD(CURDATE(),INTERVAL 1 MONTH))
```