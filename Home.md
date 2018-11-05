Kerberize home network

## Server
Install software
> 
    yum install krb5-server krb5-libs krb5-auth-dialog krb5-workstation

### Configure

* [`/etc/krb5.conf`](https://github.com/phasianus/Kerberos-home/blob/master/etc/krb5.conf)
  
I spend hours to discover that `ccname_template` and `efault_ccache_name` use different syntax.

*  create new file [`/etc/pam.d/kerberized`](https://github.com/phasianus/Kerberos-home/blob/master/etc/pam.d/kerberized)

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
I have found gdm manager is not creating tickets, I have no idea why. So I use lightdm.
>
    dnf install lightdm lightdm-gtk
    systemctl disable gdm.service
    systemctl enable lightdm.service
