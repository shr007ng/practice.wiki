Background : SS DML jobs were failing when tried running with Java7 due to kerberos authentication issue.

Terminologies :

- Kerberos is an authentication mechanism (public-private key exchnage). Can be used directly or in combination with ssh. 
- ssh_config - this is ssh client config file and is read for all ouygoing connections.
- sshd_config - this is sshd server config file and is read for all incoming connections.

Solution : Changing Preferred authentication explicitly.

Java Based

- Changing SftpService and SftpServiceFactoryBean java classes slightly. These classes are part of DML Core.

Steps followed -

- CustomSftpService and CustomSftpServiceFactoryBean java classes was created.
- explicitly "session.setConfig("PreferredAuthentications", "publickey,keyboard-interactive,password")" was set.

As result was fine, we were left with 2 options -

1.) if there is a way to set this in UNIX somewhere
2.) if DML core ready to make this change in dml-versions 

Unix Based  - Making changes in ssh_config. This will require ssh restart, as the config file will not be read unless restarted. 







