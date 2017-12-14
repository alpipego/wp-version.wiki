## 7.2.0
```
phpbrew install 7.2.0 +default+opcache+fpm+mysql+gd
```

## 7.1.12
```
phpbrew install 7.1.12 +default+opcache+fpm+mysql+gd
```

## 7.0.26
```
phpbrew install 7.0.26 +default+opcache+fpm+mysql+gd
```

## 5.6.23
```
phpbrew install 5.6.23 +default+opcache+fpm+mysql+gd
```

## 5.5.37
```
phpbrew install 5.5.37 +default+opcache+fpm+mysql+gd
```

## 5.4.45
```
phpbrew install 5.4.45 +default+opcache+fpm+mysql+gd
```

## 5.3.29
```
phpbrew install 5.3.29 +default+opcache+fpm+mysql+gd=shared
``` 

```
phpbrew ext install imagick 3.0.1
```

## 5.2.17

Neither `gd` or `imagick` working atm

### Patches
* https://raw.githubusercontent.com/Automattic/jetpack/master/tests/patches/openssl.patch
* https://raw.githubusercontent.com/Automattic/jetpack/master/tests/patches/node.patch
* https://php-fpm.org/downloads/php-5.2.17-fpm-0.5.14.diff.gz

```
phpbrew install --patch ~/.phpbrew/build/node.patch --patch ~/.phpbrew/build/openssl.patch --patch ~/.phpbrew/build/php-5.2.17-fpm-0.5.14.diff 5.2.17 +default+mysql+gd=shared -- --enable-spl --with-mysqli=/usr/bin/mysql_config --with-pdo-mysql=/usr --enable-fastcgi --enable-fpm --enable-force-cgi-redirect
```
# Imagick

Supports PHP 5.4.0+

```
phpbrew ext install imagick
```