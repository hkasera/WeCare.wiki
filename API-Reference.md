## API Documentation for WeCare

**_BASE URL_** : http://campaignindia-funlab.rhcloud.com/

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
      name: "Hope",
      metadata: {
         founder: "John Doe",
         mission: "",
         website: "hopefoundation.org.in",
         contact: "umeed@hope.in"
      },
     campaigns: [
        {
         title: "Umeed",
         img: "/img/camp4.jpeg",
         url: "/campaign/c11001",
         shortDesc: "Hope in lives of millions of people"
        },
        .
        .
       ],
     about: "HOPE foundation works to bring about change in the lives of children, young people and   vulnerable individuals. We educate children, provide healthcare and train young people and women in skills for livelihoods.",
     shortDesc: "we bring hope in millions of eyes",
     url: "/ngo/c11001",
     id: "110001"
    }