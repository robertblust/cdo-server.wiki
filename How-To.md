# Create keystore
## RSA Key for SSL (https)
keytool -keystore PATH_to_keystore\keystore -alias flatland -genkey -keyalg RSA

## Trust cert for ldaps
keytool -import -alias flatlandldaps -file <PATH>ldaps.crt -keystore PATH_to_keystore\keystore
 