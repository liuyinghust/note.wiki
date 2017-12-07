### 删除七天前的文件
    find /home/work/search/statistics/schedule/log/ -type f -ctime +7 | xargs rm -rf
