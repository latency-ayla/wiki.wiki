# Domain Models

The application's design has been split in the following areas of functionality:

* User management

* Delivery request management

There are models defined to support the required fcuntionality in each of the functional areas.

## User management

  Models in this area are:
  ```
  export interface Signin {
    nameOrEmail: string;
    password: string;
  }
  export interface Signin {
    nameOrEmail: string;
    password: string;
  }
  export interface Signup {
    email: string;
    password: string;
    userName: string;
    user_attr?: UserAttr;
  }
  export interface UserAttr {
    birthday: string;
  }
  export interface PoolData {
    UserPoolId: string;
    ClientId: string;
  }
  ```

## Delivery request management

Models in this area are:
  ```
  export interface Delivery {
  id: string;
  deliveryDate: string;
  sender: Sender;
  recipient: Recipient;
  message: Message;
  }
  export interface Message {
  id: string;
  title: string;
  description: string;
  type: string;
  fileName: string;
  file?: File;
  location?: string;
  }
  export interface Sender {
  name: string;
  email: string;
  }
  export interface Recipient {
  name: string;
  email: string;
  }
  ```