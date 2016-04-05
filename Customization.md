# Introduction

**Please note**: The repository where below changes have to done is: https://github.com/punitganshani/azurebootcamp-data. Use only **UTF-8** format for all configuration data 

The [sample configuration](https://github.com/punitganshani/azurebootcamp-data/blob/master/2016/locations/demo/data.json) is available for [Demo](http://demo-azurebootcamp.azurewebsites.net/) website 

# Getting Started

To use this template for your location, you need to follow following steps.

For example, you want to add location for city `California` in `United States` then your unique folder name through out the steps mentioned below should be like **california-united-states**

## New Pull Request

You need to create a new pull request and change the files as mentioned below.

## Change index.json file (for Mobile App)

You can skip this step if you don't want your location to appear on Mobile App (work in progress).
Edit the file in the location `/2016/index.json` to add your location

  and `index.json` appears like 

```
{
  "Locations": [
    { 
        "Name":"Singapore",
        "Folder":"Singapore",
        "WebsiteUrl":"http://sg-azurebootcamp.azurewebsites.net", 
        "Show": true
    },
    { 
        "Name":"Demo Site",
        "Folder":"Demo",
        "WebsiteUrl":"http://demo-azurebootcamp.azurewebsites.net",
        "Show": false
    }
  ]
}
```

After alteration, it should look like,

```
{
  "Locations": [
    { 
        "Name":"Singapore",
        "Folder":"Singapore",
        "WebsiteUrl":"http://sg-azurebootcamp.azurewebsites.net", 
        "Show": true
    },
    { 
        "Name":"Demo Site",
        "Folder":"Demo",
        "WebsiteUrl":"http://demo-azurebootcamp.azurewebsites.net",
        "Show": false
    },
    { 
        "Name":"California (United States)",
        "Folder":"california-united-states",
        "WebsiteUrl":"http://yourbootcampsite.com",
        "Show": true
    }
  ]
}
```

## Create a folder and data.json file (for Website)

Next, you need to create a folder at location `/2016/locations` so the new path for `United States` will be

 `/2016/locations/califoria-united-states` 

Now, copy the `data.json` from `/2016/locations/demo/data.json` to `/2016/locations/califoria-united-states/data.json` 

## Alter data.json as per your event

There are different parts of `data.json` file.

- **Location**: Name, Google Map coordinates and address of the event can be specified here This section is **optional**

```
  "Location": {
    "Name": "Demo",
    "Latitude": 1.282387,
    "Longitude": 103.850243,
    "Address": "One Marina Boulevard, Singapore"
  }

```

- **Social**: This section along with `Organizers` section will be part of Contact Us. Valid links (atleast one required) are `Meetup`, `Facebook`, `Twitter`, `Website` and `Google` This section is **mandatory**

```
  "Social": {
    "Meetup": "http://www.meetup.com/mssgug/",
    "Facebook": "https://www.facebook.com/MWAPSG"
  },
```

- **Callout**: The text and link on callout appear just below the countdown. So ideal texts are 'Call for Speakers' or 'Registration Open'. The type takes following values `default` (normal button), `info` (blue button), `warning` (orange), `success` (green), `danger` (red) This section is **optional**

```
 "Callout": {
    "Text": "Call for speakers",
    "Link": "https://www.facebook.com/MWAPSG",
    "Type": "info"
  },

```

- **Organizers**: This section along with `Social` sectionwill be part of Contact Us. Organizer Name and Email will be displayed on the website. This section is **mandatory**
 
```
  "Organizers": [
    {
      "Name": "Contact1",
      "Social": {
        "Website": "http://www.zsquad.in",
        "Email": "something@somewhere.com"
      }
    },
    {
      "Name": "Contact2",
      "Social": {
        "Website": "http://www.ganshani.com",
        "Email": "something@somewhere.com"
      }
    }
  ],
  
```

- **Sponsors**: Sponsor(s) Name, Image and Navigation Link (http) can be provided. This section is **optional** Category of Sponsor can also be defined in format "category#|categoryName" so you can have `0|Global`, `1|Platinum`, `2|Silver` etc

```
  "Sponsors": [
    {
      "Name": "Microsoft",
      "Image": "http://globalazurebootcampsg.azurewebsites.net/assets/img/sponsors/msft.png",
      "Link": "http://www.microsoft.com",
      "Category" : "1|Global"
    }
  ]
```

- **Prizes**: If you have any giveaways during the event, you can list them here with their ImageLink, Navigation Link and Name. This section is **optional**

```
  "Prizes": [
    {
      "ImageUrl": "http://www.gadgetreview.com/wp-content/uploads/2012/09/Soundstick-Wireless.jpeg",
      "Link": "http://sg.harmankardon.com/harman-kardon-product-detail_sg/soundsticks-wireless.html",
      "Name": "SoundSticks Wireless"
    }
  ]
```
    
- **Tracks**: Conceptually, an event has tracks like Developer Track, IT Pro track, Business Track, etc. Your event may have multiple tracks, or just a single one. Each track will have multiple sessions. This structure is represented as below. Sessions will be displayed in the same order as in JSON file. Speaker information will also be picked up from this JSON script and displayed in separate section. Speaker's social network link supported are `Meetup`, `Facebook`, `Twitter`, `Website` and `Google`

```
 "Tracks": [
    {
      "Name": "Developer Track",
      "Sessions": [
        {
          "Time": "8:00 AM - 8:45 AM",
          "Title": "Some New Session",
          "Speaker": {
            "Name": "Dilbert",
            "ImageUrl": "https://www.marketingtechblog.com/wp-content/uploads/2011/06/dilbert.gif",
            "Description": "I know this author",
            "Social": {
              "Twitter": "http://www.twitter.com/Dilbert",
              "Website": "http://www.Dilbert.com"
            }
          }
        },
        {
          "Time": "9:00 AM - 10:00 AM",
          "Title": "Another Session",
          "Speaker": {
            "Name": "Mickey",
            "ImageUrl": "",
            "Description": "I know this author",
            "Social": {
              "Twitter": "http://www.twitter.com/Mickey",
              "Website": "http://www.Mickey.com"
            }
          }
        }
      ]
    }

```

- **Campaigns**: If you want to run any campaign (like, sell T-Shirts or Call for speakers, etc), you can add a node like one mentioned below

```
"Campaigns": [
  {
    "Text": "T-Shirts",
    "Link": "https://www.facebook.com/MWAPSG"
  }
]
```


Submit the pull request to below repository. Once pull request is accepted, your data will be visible on your configured site

**Please note**: The repository where below changes have to done is: https://github.com/punitganshani/azurebootcamp-data
