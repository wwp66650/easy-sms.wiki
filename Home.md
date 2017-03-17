http://www.yuntongxun.com/doc/rest/sms/3_2_2_2.html

## Usage

```php
$config = [
    'gateways' => [
        'yun-tong-xun' => [
            'debug'=>false,// 是否使用测试环境
            'is_sub_account' => false,// 是否为子账户
            'account_sid' => '8xxxxxxxxxxxxxxxx4',
            'account_token' => 'dxxxxxxxxxxxxxxx7',
            'app_id' => 'qxxxxxxxxxxxxxxxx3',
        ],
    ],
];

$easySms = new EasySms($config);

$response = $easySms->gateway('yun-tong-xun')->send(13699999991, '5519', ['wwp66650','余额','888,888,888.88']);// 第二个参数为模板ID，第三个参数为模板替换数据
```