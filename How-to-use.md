## How to run Moovie.

To run Moovie in development mode; Just use steps below:

### Run on Linux
1. Install `python3`, `pip`, `virtualenv` in your system.
2. Clone the project `https://github.com/hosseinbahak/SE2`.
3. Make development environment ready using commands below.

  ```bash
  git clone https://github.com/hosseinbahak/SE2 && cd SE2/moovie
  python -m venv .venv # Create virtualenv named .venv
  source .venv/bin/activate
  pip install -r requirements.txt
  python manage.py migrate  # Create database tables
  ```

4. Put your Dataset files in `SE2/moovie` directory. You can get csv files from this link [Movie Dataset](https://www.kaggle.com/rounakbanik/the-movies-dataset) and you can get your API_KEY from [here](https://www.themoviedb.org/signup)
5. create .env file in SE2/moovie and then put 
  ```
  #.env
  SECRET_KEY=yoursecretkey 
  API_KEY=yourapikey
  ```
into .env file.

6. If you want to select only a portion of movies_metadata.csv and credits.csv files you can run SE2/moovie/scripts/* files. The first script is import_movies.py that prints only a small part of movies_metadata.csv file and then get the credits related to new movies_metadata with import_credits.py file.
7. Run `python manage.py load_movies_metadata_data` to load your dataset into DB.
8. Run `Moovie` using `python manage.py runserver`
9. Go to [http://localhost:8000](http://localhost:8000) to see your Moovie version.

### Run on Windows
If You're On A Windows Machine , Make Environment Ready By Following Steps Below:

1. Install `python3`, `pip`, `virtualenv` in your system.
2. Clone the project `https://github.com/hosseinbahak/SE2`.
3. Make development environment ready using commands below:

  ```bash
  git clone https://github.com/hosseinbahak/SE2 && cd SE2/moovie
  virutalenv -p "PATH\TO\Python.exe" build # Give Full Path To python.exe
  build\Scripts\activate # Activate The Virutal Environment
  pip install -r requirements.txt
  python manage.py migrate  # Create database tables
  ```

4. Put your Dataset files in `SE2/moovie` directory. You can get csv files from this link [Movie Dataset](https://www.kaggle.com/rounakbanik/the-movies-dataset) and you can get your API_KEY from [here](https://www.themoviedb.org/signup)
5. create .env file in SE2/moovie and then put 
  ```
  #.env
  SECRET_KEY=yoursecretkey 
  API_KEY=yourapikey
  ```
into .env file.

6. If you want to select only a portion of movies_metadata.csv and credits.csv files you can run SE2/moovie/scripts/* files. The first script is import_movies.py that prints only a small part of movies_metadata.csv file and then get the credits related to new movies_metadata with import_credits.py file.
7. Run `python manage.py load_movies_metadata_data` to load your dataset into DB.
8. Run `Moovie` using `python manage.py runserver`
9. Go to [http://localhost:8000](http://localhost:8000) to see your Moovie version.


## Run tests

To run tests in Moovie simply use `python manage.py test`.

If you want more verbosity you can use `-v` option with `0, 1, 2, or 3.`; e.g. `python manage.py test -v2`