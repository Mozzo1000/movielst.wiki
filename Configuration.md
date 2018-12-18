The `movielst` configuration file is located in the users home directory.  
`~/.movielst/config.ini`
All defaults are recommended settings but some will be needed to be changed in various situations.

#### Explanation : 
* default : the default value of the configuration. None means that it's left blank.
* options : some can only be configured with certain values. options are values that are allowed.


## General
#### `log_level`  
The level of logging that will be made to the log file(s). Uses [Python logging levels](https://docs.python.org/2/library/logging.html#logging-levels)  

_default:_ INFO  
_options:_ [Python logging levels](https://docs.python.org/2/library/logging.html#logging-levels)   

#### `log_location`  
The location of the log file. Name will always be `movielst.log`

_default:_ ~/.movielst/

## Index
#### `location`
The location of the index file. Name will always be `movies.db`

_default:_ ~/.movielst/

#### `min_size_to_index`
The minium size required for a movie file to be detected by the indexer. Written in MB(megabytes)

_default:_ 25

## API
#### `use_external_api`
Chooses which supported API to request information from.

_default:_ omdb
_options:_ omdb, tmdb

#### `omdb_api_key`
The API key to use for OMDb requests. Register one [here.](http://www.omdbapi.com/apikey.aspx)

_default:_ None

#### `tmdb_api_key`
The API key to use for TMDb requests. Register one [here.](https://developers.themoviedb.org/3/getting-started/introduction)

_default:_ None

## Web
#### `host`
Sets the ip address for the internal dev server.

_default:_ localhost

#### `port`
Sets the port for the internal dev server.

_default:_ 5000

#### `require_login`
If the web interface requires a user to be logged in.

_default:_ False   
_options_: True, False