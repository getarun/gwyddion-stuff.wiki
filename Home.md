Welcome to the gwyddion-stuff wiki!
___
##### This creates thumbnails for all .dat data in the given PATH
    PATH=/home/ga32xan/Network/private/Promotion/Daten
    find $PATH -type f -name '*.dat*' -print0 | xargs -0 -n 1 gwyddion-thumbnailer --update tms large
___