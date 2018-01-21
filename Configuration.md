# Format of `config.json`

* Only need to specify 2 field:
    * `input`: image array you want to put it on meme template. 
        * Every element need to specified `size`, `loc` and `src` for it!
    * `bg`: specify the awesome meme as background template.
        * Only need to specify the url to image source.

```
{
    "input":[
        {
            "src": <image 1 url>,
            "size": {
                "w": <the width size you want>,
                "h": <the height size you want>
            },
            "loc": {
                "top": <location of top in your background template>,
                "left": <location of left in your background template>
            }
        },
        ...... (more image if you want, using same format as above!)
    ],
    "bg":{
        "src": <background template url>
    }
}
```
