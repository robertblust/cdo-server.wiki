# Create keystore
## RSA Key for SSL (https)
keytool -keystore PATH_to_keystore\keystore -alias flatland -genkey -keyalg RSA

## Trust cert for ldaps
keytool -import -alias flatlandldaps -file <PATH>ldaps.crt -keystore PATH_to_keystore\keystore

# Xcore Gen Model Annotations
``
@GenModel(featureDelegation="Dynamic",
       rootExtendsClass="org.eclipse.emf.internal.cdo.CDOObjectImpl",
       rootExtendsInterface="org.eclipse.emf.cdo.CDOObject",
       modelPluginVariables="org.eclipse.xtext.xbase.lib org.eclipse.emf.ecore.xcore.lib org.eclipse.emf.cdo",
       childCreationExtenders="true")
``