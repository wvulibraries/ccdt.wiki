# [TNT Search Driver](https://github.com/teamtnt/laravel-scout-tntsearch-driver) (using [Scout](https://github.com/laravel/scout)) Benchmark Results

The objective of the tests is to see how well does TNT Search work. 

## 1. Environment

* **Operating System:** `Centos 7.2` on `vagrant`
* **Memory:** `2048 mb`
* **CPU:** `3 Cores` (virtual)
* **Laravel:** `Laravel 5.3`
* **Scout:** `v2.0.3`
* **TNT Search Driver:** `v2.0.5`
* **Table Size:** `1157194 Records (~1.2 Million)`
* **Other:** `Chrome with cache disabled`

## 2. Procedure

To benchmark the performance, the environment is kept constant and tests are conducted. For each test different settings are applied and execution time is measured at three levels. Following are the details:

## 2.1 Tests

* **Keywords exists:** A known search query that matches one or more records is tested for a successful search.
* **Keywords don't exists:** A random search string that doesn't match any records 

## 2.2 Settings

* **Vanilla (out of the box):** Base installation of driver without any tweaking.
* **Restricted Columns:** Restricting the columns to only interesting attributes
* **Fuzzy Search:** Enabling fuzzy text search
* **Full Optimization:** Restricted Columns + Fuzzy Search

## 2.3 Execution Time

* **Server (Query+Processing):** Measured as the time taken to execute query, paginate and return to the server via `Model::search('Bugs Bunny')->paginate();`
* **Render(View):** Measured as time taken to serve the view with the records
* **Total:** Some validation logic + Server + Render time (measured using chrome dev tools)

## 3. Results

> All the results are in `seconds (s)` and averaged over five runs

## 3.1 Keywords exist

Following search term is used: `farmers west virginia`

| Setting                      | Server (Query+Processing) | Render(View) | Total   |
| ---------------------------- | ------------------------- | ------------ | ------- |
| **Vanilla (out of the box)** | `4.93s`                   | `0.51s`      | `5.44s` |
| **Restricted Columns**       | -                         | -            | -       |
| **Fuzzy Search**             | -                         | -            | -       |
| **Full Optimization**        | -                         | -            | -       |

# References

1. [Measuring laravel execution time](https://stackoverflow.com/a/20412535/4085019)
2. [Benchmarking Laravel, Symfony, & Zend](https://medium.com/@taylorotwell/benchmarking-laravel-symfony-zend-2c01c2b270f8)