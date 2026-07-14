{
  "manifestVersion": 1,
  "id": "jav36",
  "name": "JAV36",
  "type": "video_extension",
  "version": "1.0.0",
  "author": "Custom",
  "description": "JAV36 视频搜索与播放扩展",

  "settings": [
    {
      "key": "baseUrl",
      "label": "网站地址",
      "type": "url",
      "required": true,
      "default": "https://jav36.com"
    }
  ],

  "home": {
    "method": "GET",
    "url": "{{settings.baseUrl}}/"
  },

  "category": {
    "method": "GET",
    "url": "{{settings.baseUrl}}/categories/"
  },

  "search": {
    "method": "GET",
    "url": "{{settings.baseUrl}}/search/{{keyword}}/",
    "timeoutMs": 30000
  },

  "detail": {
    "method": "GET",
    "url": "{{url}}"
  },

  "play": {
    "method": "GET",
    "url": "{{url}}"
  },

  "mapping": {
    "title": [
      "title",
      "name"
    ],

    "cover": [
      "cover",
      "image",
      "thumbnail"
    ],

    "url": [
      "url",
      "href"
    ],

    "description": [
      "description",
      "content"
    ],

    "actor": [
      "actor",
      "star"
    ],

    "tags": [
      "tags",
      "category"
    ]
  },

  "actions": [
    "open_detail",
    "open_play"
  ],

  "limits": {
    "timeoutMs": 30000
  }
}# jianping