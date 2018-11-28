## About
**ClipCoin** (**CC**) is universal interactive loyalty platform. A mission of CC is to involve customer in process of sharing [personal data](https://ec.europa.eu/info/law/law-topic/data-protection/reform/what-personal-data_en) with retailers.

## Abstract
**ClipCoin Api** (Api) is RESTful service to provide communication between Customer (buyer), Retailer (seller) and CC (loyalty platform). Api uses authentication with [jwt](https://jwt.io/).  
[See full api schema](http://technobee.elementstore.ru/swagger/index.html) with models.

## Terms

* **ClipCoin** (as platform)- is universal interactive loyalty platform  
* **ClipCoin** (as currency, further **coin**) - is CC platform official crypto currency. Used for rewarding and accounting  
* **Uid** is [Unique Identifier](https://en.wikipedia.org/wiki/Universally_unique_identifier) of entity
* **Contact** any contact information such as email, phone, url etc.
* **Customer** - a store visitor. CC mobile application user  
* **Retailer** - a seller, owner of stores (shopping **spaces**)  
* **Brand** is a name, sign, symbol, slogan or anything that is used to identify and distinguish a specific product, service, or business  
* **Space** is an area with **peripherals** (usually accociated with **store**)  
* **Mall** is covered shopping area  
* **Store** is any type of shop  
* **Peripherals** - CC devices: access points, beacons and store wifi networks  
* **Access point** - [microcomputer](https://www.raspberrypi.org/)-based WAP. Provides wireless connections with **customer** devices  
* **Beacon** - [BLE-beacon](https://en.wikipedia.org/wiki/Bluetooth_low_energy_beacon) intended to validate customer location in store  
* **Wifi** - **retailer** wifi point, available in the **space**  
* **Person** - is natural person and associated [personal data](https://ec.europa.eu/info/law/law-topic/data-protection/reform/what-personal-data_en)  
* **User** - user of **CC** digital information services (mobile application, api, web portal)  
* **Activity** - a rewarding/not rewarding **customer** activity, tracking by **CC** digital information services    
* **Contract** - a tuple of **retailer**, **activity** and **reward**  
* **Contract Template** - set of **contracts** with no associations. Used to create **contrace package**  
* **Contract Package** - set of **contracts**, associated with **retailer**  
* **Contract Offer** - an offer between **customer** and **contract**  
* **Promocode** - a system-generated string that customers can enter into a promotional box in mobile application to obtain a discount on their purchase  
* **Invite** - is customer-to-customer invitation into defined brand store  
* **Cashback** - a CC refund policy  
* **Order** - an order to charge from customer to retailer. Basic scenario is cashback contract  


## Controllers

### Account

**Account** is intended to provide registration and authorization actions in SC service. Its allows unauthorized requests.
In case when user set phone number as Login which matches regex `^(\+\d{1,2}\s)\(?\d{3}\)?[\s.-]\d{3}[\s.-]\d{4}$` it will be saved as login and phone number.
If user set e-mail as Login `^([a-zA-Z0-9_\-\.]+)@((\[[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.)|(([a-zA-Z0-9\-]+\.)+))([a-zA-Z]{2,4}|[0-9]{1,3})(\]?)$` it will be saved as login and e-mail number.

* Registration

  http method: `post`  
  route: `/api/account/register`  
  consume: _RegisterDTO_ (in request body):
  produce: [bearer token](https://tools.ietf.org/html/rfc6750)

* Login

  method: `post`  
  route: `/api/account/login`  
  consumes: _LoginDTO_ (in request body)
  produce: [bearer token](https://tools.ietf.org/html/rfc6750)  

### User

Consist of single request thats return authorized user by its token:

  method: `get`  
  route: `/api/user`  
  produce: _UserDTO_

### Person

* Get person data

  method: `get`  
  route: `/api/person`  
  produce: _PersonDTO_  

* Modify person data

  method: `put`  
  route: `/api/person`  
  consume/produce: _PersonDTO_  

* Create person contact

  method: `post`  
  route: `/api/person/contact`  
  consume/produce: _ContactDTO_  

### Customer

* Get customer information

  method: `get`  
  route: `/api/Customer`  
  produce: _CustomerDTO_

* Get active device

  method: `get`  
  route: `/api/Customer/mobile/active`  
  produce: _MobileDeviceDTO_

* Add/Update customer mobile device

  method: `put`  
  route: `/api/Customer/mobile`  
  consume/produce: _MobileDeviceDTO_
  description: attach new device to customer or update existed. Updating if _MobileDeviceDTO_ includes a known mac address,  otherwise creating new.  

* Delete customer device

  method: `put`  
  route: `/api/Customer/mobile/{deviceUid}`  

* Сheck the involvement of the person by phone number

  method: `get`  
  route: `/api/Customer/involved/{phone number}`  

### Contact

Person is able to store set of contacts (see **Person** controller) in mobile application.
**Contact** controller, in turn, provides operations over contacts:

* Update

  method: `put`  
  route: `/api/Contact`
  consume/produce: _ContactDTO_  

* Delete

  method: `delete`  
  route: `/api/Contact/{contactUid}`  

### Contract

Each customer able to view retailer contracts and sign/unsign any contract offer. Contract offer fixes contract conditions for customer (to prevent contract conditions changing after offer have been signed).

* Get retailer contracts

  method: `get`  
  route: `/api/contract/retailer/{retailerUid}/{brandUid?}`   
  produces: active contracts as collection of _ContractDTO_  

* Start contract

  method: `get`
  route: `/api/start/{contractUid}`  
  produces: contract task as _ContractTaskDTO_ 

* Customer has opportunity to generate one promocode per brand (from store in which he is located now)

  method: `post`  
  route: `/api/Contract/promocode/{storeUid}`  
  produces: promocode (string)

* Customer can apply brand promocode in mobile application and get bonus after first vizit to the store

  method: `get`  
  route: `/api/Contract/promocode/{promoCode}`
  
* Customer is able to invite friends- CC members

  method: `post`  
  route: `/api/Contract/invite/{receipientPhone}`  
  produces: _InviteDTO_
  
* Get customer posted invites

  method: `get`  
  route: `/api/invite/posted`  
  produces: collection of posted _InviteDTO_
  
* Get invitations received by the client, with the exception of completed and deleted

  method: `get`  
  route: `/api/invite/received`  
  produces: collection of received _InviteDTO_
  
* Accept invite

  method: `put`  
  route: `/api/invite/{inviteUid}`
  
* Cancel invite

  method: `delete`  
  route: `/api/invite/{inviteUid}`
  
* In some cases retailer has opportunity to charge some cash (in terms of CC tokens) from customer.  
  Customer has opportunity to observe this payment orders in one of OrderState (`Open, Executing, Done`):
  
  method: `get`  
  route: `/api/orders/{OrderState}/true`  
  produces: collection of queued _OrderDTO_
  
* After payment with CC tokens, customer must put blockchain transaction id into order: 

  method: `put`  
  route: `order/pay/{orderUid}/{hashTransaction}`
  
  and confirm payment:
  
  method: `put`  
  route: `order/confirm/{orderUid}`
  
### Contract offer
* Get retailer associated offers

  method: `get`  
  route: `/api/offer/retailer/{retailerUid}`  
  consumes: `retailer Uid`  
  produces: collection of _ContractOfferDTO_

### Store

* Get store in which customer located now

  method: `get`  
  route: `/api/Store/nowinstore`  
  produces: _StoreDTO_

### Mall

* Get mall information

  method: `get`  
  route: `/api/Mall/{mallUid}`  
  produces: _MallDTO_

* Get mall collection in defined area

  method: `get`  
  route: `/api/Mall/map/{location}/{radius?}`  
  produces: collection of _MallDTO_
  example: get malls in 1km radius `[ApiHost]/api/Mall/map/77.38,49.76/1000`

* Get mall product categories

  method: `get`  
  route: `/api/Mall/categories/{mallUid}`  
  produces: collection of _ProductCategoryDTO_

* Get mall stores which sell goods of the specified category

  method: `get`  
  route: `/api/Mall/stores/{mallUid}/{productCategoryId?}`  
  produces: collection of _StoreDTO_

### Product

* Get product category vocabulary

  method: `get`  
  route: `/api/Product/categories`  
  produces: collection of _ProductCategoryDTO_  

### Store

* Get stores by location, optionaly sorted by product categories

  method: `post`  
  route: `/api/Store/map/{location}/{radius}`  
  consume: collection of _ProductCategoryDTO_  
  produce: collection of _StoreDTO_  

## Models

Api exchanges Data Transfer Objects (DTO) with consumer (mobile application, web portal, ClipCoin peripheral)
described at [swagger page](http://technobee.elementstore.ru/swagger/index.html)
## Resources

* [Api test stand](http://technobee.elementstore.ru/)
* Api uses **JSON web tokens (jwt)** for authorization.
* [Automate generated help](http://technobee.elementstore.ru/swagger/index.html) page  provides services and models definitions
***
