## 注
**本程序仅供学习使用**

## 接口说明

* 搜索入口
```
http://apis.guokr.com/flowingboard/flowingboard.json?name=handpick_search_keywords
```
结果
```
{
now: "2017-04-11T20:23:52.833256+08:00",
ok: true,
result: [
{
category: "app",
name: "handpick_search_keywords",
tilte: "果壳精选搜索推荐",
fields: [
{
resource: "",
type: "string",
description: "提供搜索",
name: "text",
label: "关键词"
}
],
is_greedy: true,
interval: 86400,
number: 8,
items: [
{
ordinal: 0,
text: "闪电侠"
},
{
ordinal: 1,
text: "自然"
},
{
ordinal: 2,
text: "美丽也是技术活"
},
......
]
}
]
}
```

* 搜索结果
```
http://apis.guokr.com/handpick/search.json?limit=20&wd=科学&offset=0
```
结果
```
{
total: 13141,
now: "2017-04-11T20:24:57.027322+08:00",
ok: true,
result: [
{
style: "article",
owner_name: "<strong>科</strong><strong>学</strong>松鼠会",
title: "what if：所有表现二战的电影时长加起来，比二战长吗？",
headline_img: "http://3.im.guokr.com/ffYNbxPDd0d9IiCZgCvQrRyYt-Qjpuiqe7Hp-zE0F1lUAQAAIQEAAEdJ.gif",
id: 15913,
summary: "提问： 第二次世界大战的历时比所有关于二战的电影的总时长加起来还长吗？这么算的话，哪场战争有着最高的电影时长：战争历时比值？ ——"
},
{
style: "article",
owner_name: "<strong>科</strong><strong>学</strong>松鼠会",
title: "what if：蜘蛛和太阳，到底哪个更容易引起我们注意",
headline_img: "http://2.im.guokr.com/6U7m-D5yjEX8y62K619Km4EIOBhvrahkhX7Uf3_K8-61AgAAeQEAAFBO.png?imageView2/1/w/640/h/480",
id: 15643,
summary: "提问： 太阳和蜘蛛哪个对我的引力更大？太阳显然在体型上完爆蜘蛛，但它同时离我更远。我在高中物理中<strong>学</strong>到的是引力与距离的平方成反比。 "
},
{
style: "article",
owner_name: "<strong>科</strong><strong>学</strong>松鼠会",
title: "what if：一个鞋盒装满什么东西最值钱",
headline_img: "http://3.im.guokr.com/f4y121jKKJA0O6o6md_nlhJ9H1euSugqi03l0L8Hodg6AQAALgEAAEdJ.gif",
id: 15880,
summary: "提问： 用什么东西（比如装满通过正当途径买来的歌曲的64GB闪存卡）填满11号鞋子的鞋盒最费钱？ —— Rick Lewis 回答"
},
...
]
}
```

* 启动图片
```
http://apis.guokr.com/flowingboard/item/handpick_open_screen_page.json
```
结果
```
{
now: "2017-04-11T19:53:33.868233+08:00",
ok: true,
result: [
{
ordinal: 0,
handpick_id: 81664,
image: "http://2.im.guokr.com/v3z-uQgduutvVHUyBjTvCBo7mUb4l273dtgWU08D5FCAAgAAwAMAAEpQ.jpg",
spec: "ad960640",
version: null,
video_link: "",
time: 5000,
display: "点击查看"
},
{
ordinal: 1,
handpick_id: 81664,
image: "http://3.im.guokr.com/BdGbCKe3pUs9u3GR7pBldDuIeJZDgVRQlugTCU5XCgWAAgAAcAQAAEpQ.jpg",
spec: "ad1136640",
version: null,
video_link: "",
time: 5000,
display: "点击查看"
},
{
ordinal: 2,
handpick_id: 81664,
image: "http://1.im.guokr.com/rDYL_5c8SW_cMrbLFke2wS1VlcxZuFIjiXCf7GrYisnuAgAANgUAAEpQ.jpg",
spec: "ad1334750",
version: null,
video_link: "",
time: 5000,
display: "点击查看"
},
{
ordinal: 3,
handpick_id: 81664,
image: "http://3.im.guokr.com/YYi5nRKX18xdkOwZi15l5NCDNo1Y_csuubbVBCxk65c4BAAAgAcAAEpQ.jpg",
spec: "ad19201080",
version: null,
video_link: "",
time: 5000,
display: "点击查看"
},
......
]
}
```

* 轮播图
```
http://apis.guokr.com/flowingboard/item/handpick_carousel.json
```
结果
```
{
now: "2017-04-11T20:00:45.465332+08:00",
ok: true,
result: [
{
ordinal: 0,
picture: "http://3.im.guokr.com/hoJk8eSEE4mC_i-Rv6Ocj0cS0vXtsxNrOrM1tdfQRNueAgAAbwEAAFBO.png?imageView2/2/w/592",
custom_title: "物理学家改行搞艺术，他做出了这些密恐的分形“彩蛋”",
article_id: 82041
},
{
ordinal: 1,
picture: "http://3.im.guokr.com/LRP4cPfnhu8Xe486Vrw7j3yJ7ODejAk5EKO99beA8WehAgAAOgEAAFBO.png",
custom_title: "《攻壳机动队》前瞻——原来你是这样的汤包",
article_id: 81949
},
{
ordinal: 2,
picture: "http://3.im.guokr.com/yUCFz_rGmsJatNOmokyCxqamTsQGP7SRF4hCxtFQZQ_RAgAATgEAAFBO.png",
custom_title: "树屋都是几块烂木板随便搭起来的？看看这些呢",
article_id: 81928
},
{
ordinal: 3,
picture: "http://1.im.guokr.com/prCU3dDMWIjMGUox0k5HFC30jUxwF3TcneYJr4N6bhyQAwAArAEAAFBO.png",
custom_title: "《质量效应：仙女座》设计师表示：对不起，我们会改的！",
article_id: 81775
},
{
ordinal: 4,
picture: "http://3.im.guokr.com/d5awnTOuwMnokQPZSF24XNorgKWtQe_xvCy5niSxvUXQAgAAUAEAAEpQ.jpg",
custom_title: "",
article_id: 81723
}
]
}
```

* 主题列表
```
http://apis.guokr.com/handpick/v2/article.json?retrieve_type=by_offset&limit=20&ad=1
```
结果
```
{
    now: "2017-04-11T19:37:27.971081+08:00",
    ok: true,
    result: [
        {
        link_v2_sync_img: "http://jingxuan.guokr.com/pick/v2/82057/sync/",
        source_name: "天了噜！",
        video_url: "",
        current_user_has_collected: false,
        likings_count: 5,
        images: [
            "http://2.im.guokr.com/30n5pzgWGdkOBPa1pP4yHjb1Ynys4gUD0sF1cszG1rlMAQAA0AAAAEpQ.jpg",
            "http://1.im.guokr.com/Xsl4ae1a3q-T4HI-f54DyoPVEVo92Kwe_kqoqyPmo0-gCAAA2gQAAFBO.png?imageView2/1/w/480/h/270",
            "http://1.im.guokr.com/RZ6QPmg82-MltB7-gbS4aZnuagAaB9DZ0cNf6cdc_N2gCAAA2gQAAFBO.png?imageView2/1/w/480/h/270",
            "http://1.im.guokr.com/nyJn4S4PAEQZALKGhHUvUguwqYKESlUkpruBBb1Etgo8AQAAKAEAAEpQ.jpg",
            "http://2.im.guokr.com/i6LUMQEBmo8B2ChVE2bf3VrX34Nh-2aRk-RZsmRixuygCAAA2gQAAFBO.png?imageView2/1/w/480/h/270",
            "http://3.im.guokr.com/52qXu5d8a0sBGhuToLpUWkH0SmMJ7qFlDCXY-EWcbhCSAAAAbAAAAEpQ.jpg",
            "http://3.im.guokr.com/lhcQqIkRY-Maa8fJ6ewlTtu2Gk099ccXd-BCfXkMwVWgCAAA2gQAAFBO.png?imageView2/1/w/480/h/270",
            "http://2.im.guokr.com/02ZAz23Mn-05Z8MlUV2WCtNh4CCAXcWAXNlYn3xHfqd2AQAAMQEAAEpQ.jpg",
            "http://1.im.guokr.com/gkck9CCeYNUojY4Nt-SO5uN6Rt5dEQbS_slHnfU-r-PAAwAA0AIAAEpQ.jpg?imageView2/1/w/480/h/360",
            "http://3.im.guokr.com/n8QXPUFsJifGYKVR0TncksyujOWwGLTXOW8D2cNMc0mABwAAOAQAAEpQ.jpg?imageView2/1/w/480/h/270",
            "http://3.im.guokr.com/ANy-RlO5-B3wcY3Ce10603MgBHrg3Aw0Z2jm1Upy7M6gCAAA2gQAAFBO.png?imageView2/1/w/480/h/270",
            "http://2.im.guokr.com/yIX5OA7hMHOZUFkCIwMqCcfy6UDPda6ho2G4tyrl2k6gCAAA2gQAAFBO.png?imageView2/1/w/480/h/270"
        ],
        video_duration: null,
        id: 82057,
        category: "entertainment",
        style: "article",
        title: "为什么我手中拿着神锤，还是不能超神？",
        source_data: {
            image: "http://2.im.guokr.com/r8PINb_RG_niPP_rsxxvHLK7HmQE9i1NZD6pWV_0VDKgAAAAoAAAAFBO.png?imageView2/1/w/160/h/160",
            summary: "吸走你的无聊时间！",
            id: 52,
            key: "天了噜！",
            title: "天了噜！"
        },
        headline_img_tb: "http://2.im.guokr.com/i6LUMQEBmo8B2ChVE2bf3VrX34Nh-2aRk-RZsmRixuygCAAA2gQAAFBO.png?imageView2/1/w/288/h/162",
        link_v2: "http://jingxuan.guokr.com/pick/v2/82057/",
        date_picked: 1491904860,
        is_top: false,
        link: "http://jingxuan.guokr.com/pick/82057/",
        headline_img: "http://2.im.guokr.com/i6LUMQEBmo8B2ChVE2bf3VrX34Nh-2aRk-RZsmRixuygCAAA2gQAAFBO.png?imageView2/1/w/640/h/480",
        replies_count: 0,
        current_user_has_liked: false,
        page_source: "http://jingxuan.guokr.com/pick/82057/?ad=1",
        author: "小浣熊爱吃干脆面",
        summary: "游戏的魅力之一就在于它能让我们使用一些我们平日用不到甚至是从未见过的武器。无论是像《瑞奇与叮当》里用一整个军械库的奇异武器炸烂敌人",
        source: "group",
        reply_root_id: 780244,
        date_created: 1491820516
        },
    ]
}
```