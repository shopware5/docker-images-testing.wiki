# Welcome to the docker-images-testing wiki!

This repository contains the code for the generation of several docker containers which can be used in other projects.

* **ghcr.io/shopware5/docker-images-testing/running**:shopware_{{ shopware_versions }}_{{ shopware_zip }}_{{ mysql_versions }}_${{ php_versions }} is the foundation container, which provides a base to run the applications
* **ghcr.io/shopware5/docker-images-testing/install**:_{{ shopware_versions }}_{{ shopware_zip }}_{{ mysql_versions }}_${{ php_versions }}_{{ consentManager }} contains a build shopware based on the git branch
* **ghcr.io/shopware5/docker-images-testing/zip**:shopware_{{ shopware_versions }}_{{ shopware_zip }}_{{ mysql_versions }}_${{ php_versions }}_{{ consentManager }} contains a build shopware based on a release zip
* **ghcr.io/shopware5/docker-images-testing/latest**:shopware_{{ shopware_versions }}_{{ shopware_zip }}_{{ mysql_versions }}_${{ php_versions }}_{{ consentManager }} contains a build shopware based on the nightly release zip of [this action](https://github.com/shopware5/shopware/actions/workflows/create-release.yml)