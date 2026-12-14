# Forecasting alert conflicts under a rolling budget

Supporting data and code for *Forecasting Alert Conflicts under a Rolling Budget in Multivariate Time-Series Anomaly Detection* by Shuangshuang Tian, Chunyang Mu and Xing Ma.

## Version 1.1

[Download the replication package](https://github.com/shuang411/rolling-alert-conflicts/releases/download/v1.1/Alert_Conflicts_Data_and_Code_v1.1.zip) from the [versioned release](https://github.com/shuang411/rolling-alert-conflicts/releases/tag/v1.1). Use the attached **Alert_Conflicts_Data_and_Code_v1.1.zip**. The automatically generated source archives contain only the repository documentation.

The package includes aggregate results for 164 series, seven derived score series, code for the two forecast histories and six admission policies, and scripts to reproduce all four figures. No raw multichannel measurements are included.

SHA-256 of the release asset

```
670f154c0a2453621b1d7f7cd14f05838c963880901aef07c363b1781495a9ca
```

## Reproduce the public checks

Extract the archive and run these commands from the directory containing `check_open.py`. The scripts were tested with Python 3.12.14.

```sh
python -m pip install numpy==2.5.5 scipy==1.18.1 matplotlib==3.10.8
python check_open.py
python check_prefix.py
python figures.py
```

The public checks cover seven series and 1,173 finite cases of the partial release bounds. The complete replay starts from fixed scores and requires separately obtained inputs. The README inside the archive explains the inputs, expected results and mapping to the tables. See SOURCES.md for attribution, transformations and access routes.

## License

Original data and documentation are available under CC BY 4.0 and original scripts under MIT. Third-party materials retain their own notices and licenses. Consult LICENSE-DATA.md, LICENSE-MIT.txt and SOURCES.md in the release asset.
