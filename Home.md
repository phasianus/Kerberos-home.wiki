Kerberize home network

## Server
Install software
> 
    yum install krb5-server krb5-libs krb5-auth-dialog krb5-workstation

### Configure

* `/etc/krb5.conf`
>
    [logging]
     default = FILE:/var/log/krb5libs.log
     kdc = FILE:/var/log/krb5kdc.log
     admin_server = FILE:/var/log/kadmind.log

    [libdefaults]
     dns_lookup_realm = false
     ticket_lifetime = 24h
     renew_lifetime = 7d
     forwardable = true
     rdns = false
     default_realm = HOME
     default_ccache_name = FILE:/tmp/krb5cc_%{uid}

    [realms]
     HOME = {
      kdc = store.local.tld
      admin_server = store.local.tld
     }

    [domain_realm]
     .local.tld = HOME
     .local = HOME

    [appdefaults]
     dns_canonicalize_hostname = true
     pam = {
      ccname_template = FILE:/tmp/krb5cc_%U
      minimum_uid=1000
     }
  
I spend hours to discover that `ccname_template` and `efault_ccache_name` use different sytanx.

* `/etc/pam.d/system-auth`
>
    auth        required      pam_env.so
    auth        required      pam_faildelay.so delay=2000000
    #auth       sufficient    pam_fprintd.so
    auth        sufficient    pam_krb5.so
    auth        sufficient    pam_unix.so  try_first_pass
    auth        requisite     pam_succeed_if.so uid >= 1000 qxuiet_success
    auth        required      pam_deny.so

    account     required      pam_unix.so broken_shadow
    account     sufficient    pam_localuser.so
    account     sufficient    pam_succeed_if.so uid < 1000 quiet
    account     [default=bad success=ok user_unknown=ignore] pam_krb5.so
    account     required      pam_permit.so

    password [success=2 user_unknown=ignore default=ignore] pam_krb5.so.
    password [success=2 default=ignore] pam_unix.so obscure use_authtok try_first_pass sha512
    password requisite           pam_deny.so
    password [success=ok default=ignore] pam_unix.so obscure use_authtok use_first_pass sha512
    password required            pam_permit.so

    session     optional      pam_keyinit.so revoke
    session     required      pam_limits.so
    -session     optional      pam_systemd.so
    session     optional      pam_mkhomedir.so umask=0077
    session     [success=1 default=ignore] pam_succeed_if.so service in crond quietuse_uid
    session     required      pam_unix.so
    session     optional      pam_krb5.so

I have to move `pam_krb5.so` before `pam_unix.so` in section `auth` and completely rewrite section `password`.


* enable services kadmin, kdc
* create host principal in kadmin
>     
    kadmin.local: addprinc -randkey host/store.local.tld@HOME



* export key tab in `kadmin`
>     
    kadmin.local:  ktadd host/store.local.tld@HOME

## Client

* on server create host principal for client: 
>     
    kadmin.local: addprinc -randkey host/tntb.local.tld@HOME

* install software
>
    yum install krb5-workstation

* on _tntb.local.tld_ instal keytab with `kadmin` (run `kadmin -p pb/admin`):
>
    ktadd -k /etc/krb5.keytab host/ntb.local.tld

 * Pam configuration and `/etc/krb5.conf` is the same as server.
