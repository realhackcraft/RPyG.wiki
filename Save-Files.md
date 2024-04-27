Save files are the files that are saved and loaded to restore a gameplay session. These include multiple maps, a single entity file (todo) per map, and many color files. These files are located in assets/, but the path will be changed once saving and loading are implemented.

# Map files

Map files include a file header and a body.

## Map header

The map header consists of many comma separated arguments, like so:
```
U: assets/map2.txt, C: assets/colors.txt
```
In this example, `U` is the path to the map north of the current map, and `C` is the color file.

| Symbols | Description                                                    | Notes                                           |
| ------- | -------------------------------------------------------------- | ----------------------------------------------- |
| `C`     | The color sheet of the map                                     | Mandatory                                       |
| `U`     | The map file north of the current map                          |                                                 |
| `D`     | The map file south of the current map                          |                                                 |
| `L`     | The map file left of the current map                           |                                                 |
| `R`     | The map file right of the current map                          |                                                 |

## Map body

The body of the map is the main part of the map file. It consists of tiles that should be displayed when rendered.

Here is an example of the body:

```
G G G G G G G
G G G T G W G
G G G G W W G
G G G W G W G
G G W W W W G
G G W W W W G
```

The tiles must be separated by ` ` and the characters in the body must be present in the color sheet. All unicode characters are technically permitted, but this project will not be making use of them for maximum compatibility with older OSes.