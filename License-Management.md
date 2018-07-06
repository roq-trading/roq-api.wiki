# License Management

The license file is used to validate gateway configuration parameters.

## Expiry

The license file is valid for a set duration, e.g. 3 months.

Warnings will be issued to the log file during the past 2 weeks.
The format is

`*** LICENSE FILE WILL EXPIRE IN 4 DAY(S) ***`

After the expiry date you should expect the gateway to abort during license file validation.
(A grace period of a few days is given after the expiry date).

## Master Account

Gateway configurations allows (and expects) you to mark exactly one account as the master account.

This account is special in the sense that you will not be able to un-license the account during the life-time of the license file.

If you want to start a new gateway, you must acquire a license file (also) containing the master account for the new gateway.
(Please consult your license agreement with respect to the maximum number of allowed gateways).

A license file contains all the master accounts you have locked for licensing.
It is an append-only file.

You may reset the list when a new license period begins.

## Examples

You have acquired a license file for an account named "A1".
This will allow you to start a gateway having the "A1" account configured as the master account.
(In fact, you can start any number of gateways, but the broker will only allow one instance to connect).

Later you open a new account, "A2" and you want to trade that as well.
All you have to do is to add this account to your configuration.
There is no need to acquire a new license file.

Then you open a development (UAT) account named "A3".
In order to use this account, you will have to acquire a new license file.
The new license file will contain parameters for both "A1" and "A3".
For ease of deployment, you may use the same license file for production as well as UAT.