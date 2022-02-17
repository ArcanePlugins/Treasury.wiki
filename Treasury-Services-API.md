# Page Information

<table>
    <tr>
        <th>Page Completion</th>
        <th>Valid as of</th>
        <th>Notes</th>
    </tr>
    <tr>
        <td>🟢 100%</td>
        <td>v1.1</td>
        <td>None</td>
    </tr>
</table>

# **Description**
The way of retrieving any of the other Treasury API's (at the date of writing, the Treasury Economy API) is the Treasury Service API. 
It needed to be created because we aim the whole Treasury API to be completely platform independent. It is inspired by Bukkit's service api, but there are some QOL (quality-of-life) differences.

**NOTE:** The Treasury Service API is not limited to only providing Treasury's APIs, you have a green pass on using it for your custom APIs on platforms which don't provide a service API, or on platforms which do if you really wish to. 

# Fundamental systems
Treasury's Service API has 2 components which are completely necessary for it to function.

## Services
A [Service](https://jd.mrivanplays.com/treasury/api/me/lokka30/treasury/api/common/services/Service.html) is where from you are going to retrieve instance of a registered class service. 

## ServiceRegistry
The [ServiceRegistry](https://jd.mrivanplays.com/treasury/api/me/lokka30/treasury/api/common/services/ServiceRegistry.html) is the way you are going to register/retrieve services. 

### Sub system: ServicePriority
The [ServicePriority](https://jd.mrivanplays.com/treasury/api/me/lokka30/treasury/api/common/services/ServicePriority.html) is the way of binding a priority to a service. Higher priority means whenever there is a request of the registered service it will be more likely to be provided.

### Sub system: Service events
Please see the [Events](https://github.com/lokka30/Treasury/wiki/Treasury-Events-API) wiki page to understand how Treasury's Events API works.

#### ServiceRegisteredEvent
The [ServiceRegisteredEvent](https://jd.mrivanplays.com/treasury/api/me/lokka30/treasury/api/common/services/event/ServiceRegisteredEvent.html) is called whenever a [Service](https://jd.mrivanplays.com/treasury/api/me/lokka30/treasury/api/common/services/Service.html) has been registered.

#### ServiceUnregisteredEvent
The [ServiceUnregisteredEvent](https://jd.mrivanplays.com/treasury/api/me/lokka30/treasury/api/common/services/event/ServiceUnregisteredEvent.html) is called whenever a [Service](https://jd.mrivanplays.com/treasury/api/me/lokka30/treasury/api/common/services/Service.html) has been unregistered.