[_Back to Home_](Home)

## Downdload XiPKI
 Download the binary of XiPKI (xipki-<version>.zip for Windows and xipki-<version>.tar.gz for other operation systems)

## Install XiPKI
 Just unpack the downloaded binary of XiPKI. The root folder of the unpacked files is xipki-<version>, like xipki-2.0.0.

## Configure XiPKI
XiPKI consists of several karaf features. A karaf feature contains of one or multiple bundles (a bundle is a jar-file with additional OSGi headers). The karaf features can be combined for different purposes. The features can be started automatically during the start of karaf by adding them to the `featuresBoot` property in file `etc/org.apache.karaf.features.cfg`, or manually after the start of karaf by calling the karaf shell `feature:install <feature name>`.

* XiPKI as only CA (default configuration)

  `featuresBoot=ssh,http-whiteboard,xipki-caserver`

* XiPKI as only OCSP responder

  `featuresBoot=ssh,http-whiteboard,xipki-ocspserver`

* XiPKI as both CA and OCSP responder

  `featuresBoot=ssh,http-whiteboard,xipki-caserver,xipki-ocspserver`

[_Back to Home_](Home)