If the poster pictures can not load you should check the log files and if you have something like this:
`failed at loading poster path from: https://api.themoviedb.org/3/movie/...`
you should check the .env file:

```
# .env
SECRET_KEY=yoursecretkey
API_KEY=yourapikey
```
if you don't have api key from [themoviedb.org](https://themoviedb.org) you should get one and put your api key here.