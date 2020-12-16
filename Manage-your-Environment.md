This page holds information how to manage and customize your environment and therefore get the most out of it.

## Manage your airflow-dev-env
![managepy.png](https://raw.githubusercontent.com/tfreundo/airflow-dev-env/main/images/managepy.png)

The [Manage CLI](https://github.com/tfreundo/airflow-dev-env/blob/main/scripts/cli/manage_cli.py) is your little helper to maximize the convenience when developing and integrating things with the airflow-dev-env.
It let's you:
* Add & start airflow-dev-env Extensions (like MongoDB)
* Add & manage Airflow Extra Packages

**Install:**
1. I would recommend to install the required packages into a venv using `python -m venv venv`
1. Install the required packages using `pip install -r requirements.txt`


### Adding Airflow Extra Packages
To install [Airflow Extra Packages](http://apache-airflow-docs.s3-website.eu-central-1.amazonaws.com/docs/apache-airflow/latest/extra-packages-ref.html) you can:
* Use the [Manage CLI](https://github.com/tfreundo/airflow-dev-env/blob/main/scripts/cli/manage_cli.py)
* Add the packages directly in the [Airflow Dockerfile](https://github.com/tfreundo/airflow-dev-env/blob/main/docker/airflow/Dockerfile)

The [Manage CLI](https://github.com/tfreundo/airflow-dev-env/blob/main/scripts/cli/manage_cli.py) has a list of checkboxes, with all available [Airflow Extra Packages](https://airflow.apache.org/docs/apache-airflow/stable/installation.html#extra-packages). You can simple check them, and they will be correctly written into your [Airflow Dockerfile](https://github.com/tfreundo/airflow-dev-env/blob/main/docker/airflow/Dockerfile).

![managepy_airflow_extrapackages.png](https://raw.githubusercontent.com/tfreundo/airflow-dev-env/main/images/managepy_airflow_extrapackages.png)

### Including airflow-dev-env Extensions (move to wiki)
For convenience, there are additional extensions that you can integrate into this development environment.

Available extensions:
* [MongoDB Extensions](https://github.com/tfreundo/airflow-dev-env-mongodb)

You can add this extension easily via the [Manage CLI](https://github.com/tfreundo/airflow-dev-env/blob/main/scripts/cli/manage_cli.py).

These extensions are intentionally not included as git submodules to keep this development environment as clean as possible.
If you don't need these extensions, they won't show up!