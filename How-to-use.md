## How to run Moovie app :)

To run Moovie in development mode; Just use steps below:

1. Install `python3`, `pip`, `virtualenv` in your system.
2. Clone the project `https://github.com/hosseinbahak/SE2`.
3. Make development environment ready using commands below;

  ```bash
  git clone https://github.com/hosseinbahak/SE2 && cd SE2/moovie
  python -m venv .venv # Create virtualenv named .venv
  source .venv/bin/activate
  pip install -r requirements.txt
  vim .env # and then put "SECRET_KEY=yoursecretkey" into that file
  python manage.py migrate  # Create database tables
  ```

4. Put your Dataset files in SE2/moovie directory. You can get csv files from this link.[Movie Dataset](https://www.kaggle.com/rounakbanik/the-movies-dataset)
5. Run `python manage.py load_movies_metadata_data` to load your dataset into DB.
6. Run `Moovie` using `python manage.py runserver`
7. Go to [http://localhost:8000](http://localhost:8000) to see your Moovie version.

## Run tests

To run tests in Moovie simply use `python manage.py test`.

If you want more verbosity you can use `-v` option with `0, 1, 2, or 3.`; e.g. `python manage.py test -v2`