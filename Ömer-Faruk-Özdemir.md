Hello there! This my wiki page. I am a senior at Bogazici University Computer Engineering. If you wish you can get more information from my github page.

### Contact
* [GitHub](https://github.com/farukozderim)


### Update With practice-app

1-I created main flask template.

2-I created structure for scholarly part of the project with open TODO functions.

3-I created an endpoint for plotting any given country as an input, day by day case no.

http://ec2-54-229-68-140.eu-west-1.compute.amazonaws.com/plotCountry?country=turkey

You can change the last part as the input country :)

Here plotDataFetch returns a json with having all covid statistics about the country.


`def plotDataFetch(countryName):`
    `link="https://api.covid19api.com/total/country/"+countryName+"/status/confirmed"`
    `r=requests.get(link)`
    `if not 'json' in r.headers.get('Content-Type'):`
        `return False`
    `return json.loads(r.text)`

`#Returns plot from total case request`
`def create_figure(countryName):`
    `j=plotDataFetch(countryName)`
    `if j==False:`
        `return False`
    `fig = Figure()`
    `axis = fig.add_subplot(1, 1, 1)`
    
    `dayNo=len(j)`
    `dayByDayTotalNo=[0]*dayNo    `
    `for i in range(len(j)):`
        `dayByDayTotalNo[i]=j[i]["Cases"]    `
    `fig = Figure()`
    `axis = fig.add_subplot(1, 1, 1)`
    `axis.plot(dayByDayTotalNo)`
    `return fig`
