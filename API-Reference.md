# API Reference

## Login & Logout

### HTTP POST /wservice/login
登录

POST DATA 示例
```
{
    name:"admin@test4s.com", // 用户名
    pwd:"7d1d8b1504f2bf1da3db3cb8751ec62f197aa124", // 密码的MD5形式
    agent:"InCarWebsite"  // 客户端的类型,可以是任意字符串
}
```

成功后,会在HTTP头部返回一个名为token的cookie,其它API需要此cookie来验证权限
```

## HTTP GET /wservice/logout
注销,会清理掉名为token的cookie  
无参数


## Fleet

### GET /api/fleet
获取所有车队  
可选的查询参数  
pageSize: 分页返回时,一页的大小,如果没有,则表示返回所有    
nextMarker: 填入上1页返回的最后一个org.id, 默认不填表示从第1页开始返回.   
sortBy: 排序属性,默认按id升序.如name-表示按name降序, id+或id表示按id升序(+号需要使用URL编码为%2b)所有其它查询参数表示过滤属性  
如果过滤条件里是一个正则表达式(如 `/.*abc.*/` ),那么进行正则表达式匹配;  
如果过滤条件里不是正则表达式,那么直接比较值是否相等匹配.  
return: { total: 34, orgs: [] }. total,符合过滤条件的对象总数;orgs,对象Org的数组  
```
GET /api/fleet?name=%2fs%2fi&biz_mode=1&pageSize=1&nextMarker=2&sortBy=name
```

### GET /api/fleet/:fleetId/vehicle
查询车队里所有的车辆  
可选的查询参数  
:fleetId 车队的id  
pageSize: 分页返回时,一页的大小,如果没有,则表示返回所有  
nextMarker: 从哪一个开始返回, 默认不填表示从第1页开始返回  
sortBy: 排序属性,默认按id升序.如id+或id表示按id升序(+号需要使用URL编码为%2b)
所有其它查询参数表示过滤属性 如果过滤条件里是一个正则表达式,那么把属性转换为字符串,做字符串匹配; 如果过滤条件里不是正则表达式,那么直接比较值是否相等匹配  
return: { total: 34, vehicles: [] }. total,符合过滤条件的对象总数;vehicles,对象Vehicle的数组
```
GET /api/fleet/199/vehicle?obd_code=INCAR0000065597&pageSize=1&nextMarker=2&sortBy=name
```

### GET /api/fleet/:fleetId/vehicle/:vehicleId
查询一台车  
:vehicleId 车辆的id
```
GET /api/fleet/199/vehicle/161
```

### POST /api/fleet/:fleedId/vehicle
向车队中增加一台车  
```javascript
{
    s4_id: 199,
    license:"鄂A11122",
    obd_code:"INCAR0000011122",
    brand:11,
    series:13
}
```

### DELETE /api/fleet/:fleetId/vehicle/:vehicleId
删除一台车  
:vehicleId 车辆的id

### GET /api/fleet/:fleetId/vehicle/:vehicleId/trip
查询某台车的所有行程数据  
可选的查询参数  
pageSize: 分页返回时,一页的大小,如果没有,则表示返回所有  
nextMarker: 从哪一个开始返回, 默认不填表示从第1页开始返回  
return: { total: 34, trips: [] }. total,符合过滤条件的对象总数;trips,对象trip的数组  

### GET /api/fleet/:fleetId/Vehicle/:vehicleId/trip/:tripId
获取单独1个行程数据  
:tripId 行程的Id  

### GET /api/fleet/:fleetId/Vehicle/:vehicleId/trip/:tripId/path
查询行程位置数据  
可选的查询参数  
pageSize: 分页返回时,一页的大小,如果没有,则表示返回所有  
nextMarker: 从哪一个开始返回, 默认不填表示从第1页开始返回  
return: { total: 34, paths: [] }. total,符合过滤条件的对象总数;paths,对象path的数组  

### GET /api/fleet/:fleetId/Vehicle/:vehicleId/trip/:tripId/detail
查询行程详情  
可选的查询参数  
pageSize: 分页返回时,一页的大小,如果没有,则表示返回所有  
nextMarker: 从哪一个开始返回, 默认不填表示从第1页开始返回  
sortBy: 排序属性,默认按createTime升序  
return: { total: 1, details: [] }. total,符合过滤条件的对象总数;details,对象detail的数组  

### GET /api/fleet/:fleetId/pos
获取组织中所有车辆的最后位置  
从t_obd_location中获取  
暂不支持分页  
暂不支持过滤  

### GET /api/fleet/:fleetId/statistics/mileage
获取车队中车辆的里程  
return:({status:'ok',total:count,statisticsData:statisticsData}).total,车辆里程总数;statisticsData,车辆里程的数组

### GET /api/fleet/:fleetId/statistics/speedmax
获取车队中车辆的超速  
return:({status:'ok',total:count,statisticsData:statisticsData}).total,车辆超速总次数;statisticsData,车辆超速的数组

### GET /api/fleet/:fleetId/statistics/speedupdown
获取车队中车辆的急加速  
return:({status:'ok',total:count,statisticsData:statisticsData}).total,车辆急加速总次数;statisticsData,车辆急加速的数组

### GET /api/fleet/:fleetId/statistics/oilused
获取车队中车辆的油耗  
return:({status:'ok',total:count,statisticsData:statisticsData}).total,车辆油耗总数;statisticsData,车辆油耗的数组

### GET /api/fleet/:fleetId/statistics/starttime
获取车队中车辆的启动次数  
return:({status:'ok',total:count,statisticsData:statisticsData}).total,车辆启动总次数;statisticsData,车辆启动的数组