#Dora API Introduce

##Client
###__construct()
    $config = array(
        array("ip" => "127.0.0.1", "port" => 9567),
        array("ip"=>"127.0.0.1","port"=>9567), //you can set more ,the client will random select one,to      increase High availability
    );

    $client = \DoraRPC\Client($config);

 * 为了提高高可用 客户端使用一组配置。
 * 实际使用过程中如果在调用的时候没有指定ip和端口，会随机从配置中找到配置使用。
 * 若发现配置连接失败则此配置会被列入黑名单，在此次调用中不会再次使用。
 * 如果所有配置都被列入黑名单无配置可用，客户端会重新启用黑名单配置进行尝试。

 * Client use a array for group of config.to improve the High availability.
 * it's will random get a IP:Port. when you have't special it.
 * IP:Port will put into blacklist .when the connect fail on the thread
 * Client will clean up the blacklist.when the config "use out" and try again.

###singleAPI($name, $param, $sync = true, $retry = 0, $ip = "", $port = "")

    $obj->singleAPI("abc", array(234, $i), true, 1);

 * $name(string): api name that you want invoke 
 * $param(array("key"=>value)):the parameter you want passed
 * $sync(bool):wait for the result?
 * $retry(int):when the connect fail.retry times
