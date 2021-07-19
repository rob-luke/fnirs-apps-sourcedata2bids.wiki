Welcome to the fnirs-apps-sourcedata2bids wiki!

## Release instructions

* Make code changes and ensure that PR tests return green
* Increase tool version in json
* Increase version number in py
* Run bosh publish -y --zenodo-token <token> fnirsapp_sourcedata2bids.json --replace
* Push local version to GitHub as it will contain a new DOI in json
* Tag new GitHub release which makes a tag