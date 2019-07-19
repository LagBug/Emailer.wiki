# Initializing
Firstly, we need to initialize the API.
```java
EmailerAPI api = new EmailerAPI();
```
# Methods
After initializing the API, there are a few methods that you can use.

```java
public Map<OfflinePlayer, EmailAddress> getVerified() {
	return plugin.getVerified();
}

public Map<OfflinePlayer, String> getPending() {
	return plugin.getPending();
}

public Session getSession() {
	return plugin.getSession();
}
```
# Events
There are specific events which you can use as well.

```java
@EventListener
public void onEmailSend(EmailSendEvent e) {
         Emailer email = e.getEmail();
}

@EventListener
public void onPlayerVerify(PlayerVerifyEvent e) {
         Player p = e.getPlayer();
}
```