### Regular setup
* add env variables or overwrite the values in the properties `incubator-pinot/thirdeye/thirdeye-dashboard/config/data-sources/data-sources-config.yml`
```
Eg: //?$MYSQL_HOSTNAME:?$MYSQL_PORT/?$THIRDEYE_DATABASE?allowPublicKeyRetrieval=true&

with

jdbc:mysql://localhost:3306/thirdeye?allowPublicKeyRetrieval=true&
```
* add env variables or overwrite the values in the properties "incubator-pinot/thirdeye/thirdeye-dashboard/config/persistence.yml"

* in `incubator-pinot/thirdeye/thirdeye-frontend/pom.xml`
replace `<arguments>run build:${THIRDEYE_ENV} --prod --output-path=../thirdeye-dashboard/src/main/resources/app</arguments>` with `<arguments>run build --prod --output-path=../thirdeye-dashboard/src/main/resources/app</arguments>`

### To disable Google login or to use default login
* make `authEnabled: false` in `incubator-pinot/thirdeye/thirdeye-dashboard/config/dashboard.yml`

* in `incubator-pinot/thirdeye/thirdeye-frontend/app/pods/components/login-form/template.hbs` replace existing code with 
```
<form id="login-form">
  {{input
  value=username
  class="nacho-login-form__input"
  placeholder="Username"
  id="login-username"}}

  {{input
  value=password
  class="nacho-login-form__input"
  placeholder="Password"
  id="login-password"
  type="password"}}

  <p class="nacho-login__login-error">{{if errorMessage errorMessage}}</p>

  <button type="submit" form="login-form" value="submit" {{action "onLogin"}} class="nacho-login-button">
    Login
  </button>
</form>
```

### To use slack alerts

* set `SLACK_TOKEN` env variable. This should be slack api token. Not webhook url

### Exec steps
* run `mvn clean install -Dmaven.test.skip=true` for building both thirdeye-frontend and thirdeye-backend
* run `mvn clean install -Dmaven.test.skip=true -DskipTests -Dmaven.javadoc.skip=true -rf :thirdeye` for building only thirdeye-backend. useful for changes made in thirdeye backend code (except `incubator-pinot/thirdeye/thirdeye-frontend`)
* To speed up the exec, following command will run Multi threaded Maven build
`mvn -T 4C clean install -Dmaven.test.skip=true -DskipTests -Dmaven.javadoc.skip=true -rf :thirdeye`