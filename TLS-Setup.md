# Communication Encryption - NOT FINISHED - See PR [#110](https://github.com/xaque208/puppet-bacula/pull/110)

In order to enable [communication encryption](http://www.bacula.org/5.1.x-manuals/en/main/main/Bacula_TLS_Communications.html) between the Bacula components, the `tls_*` parameters must be used.  The following example shows how these settings are set in my Bacula profile (parameter names follow the Bacula setting names detailed in the [bacula documentation](http://www.bacula.org/5.1.x-manuals/en/main/main/Bacula_TLS_Communications.html)):

```puppet
$bacula_ssldir = "/usr/local/etc/bacula/certs"

$tls_ca_certificate_file = "${bacula_ssldir}/ca.crt"
$tls_dh_file             = "${bacula_ssldir}/dh-params.pem"
$tls_certificate         = "${bacula_ssldir}/${facts['networking']['fqdn']}.crt"
$tls_key                 = "${bacula_ssldir}/${facts['networking']['fqdn']}.key"

# Manage $tls_ca_certificate_file, $tls_dh_file, $tls_certificate and $tls_key files here.
# See notes bellow.

class { 'bacula':
  # ...
  tls_enable              => 'yes',
  tls_require             => 'yes',
  tls_verify_peer         => 'yes',
  tls_ca_certificate_file => $tls_ca_certificate_file,
  tls_dh_file             => $tls_dh_file,
  tls_certificate         => $tls_certificate,
  tls_key                 => $tls_key,
}
```

**Note:** this configuration encrypts *communication* only and does not encrypt the backed-up data.  If you are interested in the latest, see [[PKI Setup]].

## Certificates and Keys Setup

### Using Puppet's Public-Key Infrastructure

Puppet use it's own Public-Key Infrastructure (PKI) for encrypting communication, therefore you may want to reuse this material to configure encryption.  In he example above, Bacula is configured to find keys in `/usr/local/etc/bacula/certs`.  We can copy the puppet certificates and key in this directory:

```puppet
file { $bacula_ssldir:
  ensure => directory,
  owner  => 'root',
  group  => 'bacula',
  mode   => '0750',
}

file { $tls_ca_certificate_file:
  ensure => present,
  owner  => 'root',
  group  => 'bacula',
  mode   => '0644',
  source => 'file:///etc/puppetlabs/puppet/ssl/certs/ca.pem',
}

file { $tls_certificate:
  ensure => present,
  owner  => 'root',
  group  => 'bacula',
  mode   => '0644',
  source => "file:///etc/puppetlabs/puppet/ssl/certs/${facts['networking']['fqdn']}.pem",
}

file { $tls_key:
  ensure => present,
  owner  => 'root',
  group  => 'bacula',
  mode   => '0640',
  source => "file:///etc/puppetlabs/puppet/ssl/private_keys/${facts['networking']['fqdn']}.pem",
}
```

### Using another Public-Key Infrastructure

At your convenience, you may choose to build a PKI for Bacula.  In such a situation, fetching the different certificates and keys from the Puppet Master will probably make sense:

## Configuring Diffie–Hellman key exchange

To enable [forward secrecy](https://en.wikipedia.org/wiki/Forward_secrecy), use the `tls_dh_file` parameter of the `bacula` class to point to a generated Diffie-Hellman parameters file.  You can generate one using:

```puppet
exec { 'bacula-dhparams':
  command  => "openssl dhparam -out ${tls_dh_file} -5 2048",
  path     => '/usr/bin',
  creates  => $tls_dh_file,
  provider => 'shell',
}
```