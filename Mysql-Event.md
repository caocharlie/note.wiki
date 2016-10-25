`CREATE EVENT UPDATE_YESTD_LEARN_NUM`  
`ON SCHEDULE EVERY 1 DAY STARTS TIMESTAMP '2016-10-26 00:01:00'`  
`DO UPDATE course SET yestodayLearnNum=learningNum;`
-- 创建计划任务，设置第一次执行时间为'2016-10-26 00:01:00'，并且每天执行一次   

`   set time_zone = '+8:00';  
    set GLOBAL event_scheduler = 1;  
      
    -- 设置该事件使用或所属的数据库base数据库  
    use test;  
      
    # 如果原来存在该名字的任务计划则先删除  
    drop event if exists upload_to_sdmp;  
      
    # 设置分隔符为 '$$' ，mysql默认的语句分隔符为 ';' ，
      这样在后续的 create 到 end 这段代码都会看成是一条语句来执行  
    DELIMITER $$  
    # 创建计划任务，设置第一次执行时间为'2014-07-30 10:00:00'，并且每天执行一次  
    create event upload_to_sdmp   
    on schedule every 1 day starts timestamp '2014-07-30 10:00:00'  
    #on schedule every 1 SECOND  
    do  
      
    # 开始该计划任务要做的事  
    begin  
      
      
    -- do something 编写你的计划任务要做的事  
        INSERT aaa VALUES (3,'222');  
        INSERT aaa VALUES (2,'222');  
      
    -- 结束计划任务  
    end $$  
      
    # 将语句分割符设置回 ';'  
    DELIMITER ;  
`