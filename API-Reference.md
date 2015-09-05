## API Documentation for WeCare

**_BASE URL_** : http://campaignindia-funlab.rhcloud.com/

API List : 

* [Get all campaigns](https://github.com/hkasera/WeCare/wiki/API-Reference#1-get-all-campaigns)
* [Get campaign detail](https://github.com/hkasera/WeCare/wiki/API-Reference#2-get-campaign-detail)
* [Get ngo detail](https://github.com/hkasera/WeCare/wiki/API-Reference#3-get-ngo-detail)

### 1. Get all campaigns

**URL** : /get/campaigns

**Method** : GET

**Response** : 

    [        
       {
            img:'/img/camp1.jpeg',
            name:'Udaan',
            ngo: {
               name : 'Hope Foundation',
               url : '/ngo/n111001'
            },
            shortDesc: 'Rise and fly',
            url: '/campaign/c11001',
            id: '110001'
        },
        {
            img:'/img/camp2.jpeg',
            name:'Hope',
            ngo: {
               name : 'Hope Foundation',
               url : '/ngo/n111001'
            },
            url: '/campaign/c11001',
            shortDesc: 'We make you see the world with a new hope..'
        },
        .
        .
    ]

### 2. Get campaign detail

**URL** : /get/campaign/:id

**Method** : GET

**Response** : 

    {
       img: "/img/camp1.jpeg",
       name: "Udaan",
       ngo: {
         name: "Hope Foundation",
         url: "/ngo/n111001",
         id: "n111001"
      },
      metadata: {
        start: "",
        ends: "",
        mission: "",
        website: "hopefoundation.org.in/umeed",
        progress: "60",
        contact: "umeed@hope.in"
     },
     activities: [
       {
         title: "Healthcare",
         img: "/img/camp12.jpeg",
         desc: "Free diagnosis and awareness among people"
       },
       .
       .
     ],
      about: "Umeed's mission is to help people with disabilities, or at high risk for disabilities, reach their maximum potential and be included in society.",
      shortDesc: "Rise and fly",
      url: "/campaign/c11001",
      id: "110001"
     }

### 3. Get ngo detail

**URL** : /get/ngo/:id

**Method** : GET

**Response** : 

    {
    "_id":"55ea6de58954ab2ee35c2ee0",
    "about":"HOPE foundation works to bring about change in the lives of children, young people and vulnerable individuals. We educate children, provide healthcare and train young people and women in skills for livelihoods.",
    "campaigns":[
        {
            "_id":"55ea6e3f8954ab2ee35c2ee1",
            "about":"Umeed's mission is to help people with disabilities, or at high risk for disabilities, reach their maximum potential and be included in society.",
            "activities":[
                {
                    "_id":"55ea699322554a4298242cc7",
                    "desc":"Free diagnosis and awareness among people",
                    "img":"/img/camp12.jpeg",
                    "title":"Healthcare"
                },
                {
                    "_id":"5ea6a2a021312a7964c62fa",
                    "desc":"Distribute food to needy",
                    "img":"/img/camp5.jpeg",
                    "title":"Food"
                },
                {
                    "_id":"55ea6a46021312a7964c62fb",
                    "desc":"Help motivate children to do extraordinary activities",
                    "img":"/img/camp9.jpeg",
                    "title":"Motivate"
                }
            ],
            "contact":{
                "website":"hopefoundation.org.in/umeed",
                "email":"umeed@hope.in",
                "fb_link":"https://www.facebook.com/umeed",
                "tw_link":"https://www.twitter.com/umeed"
            },
            "img":"/img/camp1.jpeg",
            "metadata":{
                "startsOn":"2015-08-29T16:04:34-04:00",
                "endsOn":"2015-10-29T16:04:34-04:00"
            },
            "mission":"Health awareness",
            "name":"Udaan",
            "ngo":{
                "_id":"55ea6de58954ab2ee35c2ee0",
                "name":"Hope",
                "shortDesc":"we bring hope in millions of eyes"
            },
            "progress":60,
            "shortDesc":"Rise and fly",
            "subTitle":"a campaign by Hope Foundation Inc.",
            "url":"/campaign/c11001"
        },
        {
            "_id":"55ea74cad14793b713935132",
            "about":"Umeed's mission is to help people with disabilities, or at high risk for disabilities, reach their maximum potential and be included in society.",
            "activities":[
                {
                    "_id":"55ea699322554a4298242cc7",
                    "desc":"Free diagnosis and awareness among people",
                    "img":"/img/camp12.jpeg",
                    "title":"Healthcare"
                },
                {
                    "_id":"5ea6a2a021312a7964c62fa",
                    "desc":"Distribute food to needy",
                    "img":"/img/camp5.jpeg",
                    "title":"Food"
                },
                {
                    "_id":"55ea6a46021312a7964c62fb",
                    "desc":"Help motivate children to do extraordinary activities",
                    "img":"/img/camp9.jpeg",
                    "title":"Motivate"
                }
            ],
            "contact":{
                "website":"hopefoundation.org.in/umeed",
                "email":"umeed@hope.in",
                "fb_link":"https://www.facebook.com/umeed",
                "tw_link":"https://www.twitter.com/umeed"
            },
            "img":"/img/camp1.jpeg",
            "metadata":{
                "startsOn":"2015-08-29T16:04:34-04:00",
                "endsOn":"2015-10-29T16:04:34-04:00"
            },
            "mission":"Health awareness",
            "name":"Lorem",
            "ngo":{
                "_id":"55ea6de58954ab2ee35c2ee0",
                "name":"Hope",
                "shortDesc":"we bring hope in millions of eyes"
            },
            "progress":60,
            "shortDesc":"Rise and fly",
            "subTitle":"a campaign by Hope Foundation Inc.",
            "url":"/campaign/c11001"
        }
    ],
     "contact":{
        "website":"hopefoundation.org.in",
        "email":"contact@hope.in",
        "fb_link":"https://www.facebook.com/hope",
        "tw_link":"https://www.twitter.com/hope"
    },
    "metadata":{
        "joined":"2014-08-29T16:04:34-04:00",
        "founder":"John Doe"
    },
    "mission":"Child care",
    "name":"Hope",
    "shortDesc":"we bring hope in millions of eyes"
    }