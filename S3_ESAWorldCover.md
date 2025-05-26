The `S3_ESAWorldCover` product outputs a land cover classification image from ESA World Cover data using the parameters specified.

PDFs for the ESA World Cover data are available for version 1 (2020) and version 2 (2021).
- [PDF_V1](https://esa-worldcover.s3.eu-central-1.amazonaws.com/v100/2020/docs/WorldCover_PUM_V1.0.pdf)
- [PDF_V2](https://esa-worldcover.s3.eu-central-1.amazonaws.com/v200/2021/docs/WorldCover_PUM_V2.0.pdf)
## Arguments
### Primary Arguments
- `--point1` and `--point2` are the coordinates of the bounding box.
- `--output` is the output file path | default: `output/{type}_*date_time*.tif` where `*date_time*` is a placeholder for the current date and time

### S3 ESA World Cover Arguments

The following arguments are specific to the `S3_EsaWorldCover` product:

- `-v` or `--version`: The version of the ESA World Cover (1 for 2020, 2 for 2021).
- `--disable_cache`: Disable the use of cache. *Default is to use cache.*

### Example Usage

Here is an example of how to use the `S3_EsaWorldCover` class with the required arguments:

```bash
python main.py -p1 46.1 14.6 -p2 46.2 14.7 s3_esaworldcover -v 2 --disable_cache  -o /path/to/output.tif
```