# RGB
The `RGB` product outputs a true-color image from Sentinel-2 data.
## Arguments

- `--brightness`: A float value that sets the brightness factor for the image. *The default value is 2.5.*

### Primary Arguments
- `--point1` and `--point2` are the coordinates of the bounding box.
- `--output` is the output file path | default: `output/{type}_*date_time*.tif` where `*date_time*` is a placeholder for the current date and time

### Sentinel Hub Arguments

The following arguments are common for Sentinel Hub requests and are used across different products, including `RGB`:

- `--client_id`: The Client ID for Sentinel Hub authentication.
- `--client_secret`: The Client Secret for Sentinel Hub authentication.
- `-sd` or `--start_date`: The start date for the data request in the format `YYYY-MM-DD`.
- `-ed` or `--end_date`: The end date for the data request in the format `YYYY-MM-DD`.
- `-cc` or `--cloud_coverage`: The maximum cloud coverage percentage allowed for the images. *The default value is 20%.**
- `--resolution`: The resolution of the image in meters per pixel. *Default is the highest resolution available.*

### Example Usage


Here is an example of how to use the `RGB` class with the required arguments:

```bash
python main.py rgb -p1 46.1 14.6 -p2 46.2 14.7 --client_id your_client_id --client_secret your_client_secret -sd 2020-06-01 -ed 2020-06-30  --resolution 10  -o /path/to/output
```