# Event model
Redux is a global state management pattern that drives the processes followed by the application. It can be considered a state machine that controls the way the application works.
The state is represented by a javascript object with all relevant state information and its changes are triggered by diferent action being dispatched and processed.

The state object can be composed as a fractal from state elements used in different areas of functionality. The state managed by redux is built to facilitate the implementation of the following funtionality:

## User/Session management

  The application implements mechanisms to authenticate and enroll users. It also manages user sessions.

### State

  State element for user/session management is defined as:

  ```
  export enum SignedInState {
    INIT,
    SIGNEDINOK,
    SIGNEDINNOK,
  }

  export enum SignedUpState {
    INIT,
    SIGNEDUPOK,
    SIGNEDUPNOK,
  }  
  export interface State {
  // User that signs in or signs up
  user: Signup | undefined;
  // State of user signin
  signedInState: SignedInState;
  // State of user signup
  signedUpState: SignedUpState;
  // SignIn error message
  signInErrorMessage: string | undefined;
  // SignOut error message
  signUpErrorMessage: string | undefined;
}
}
  ``` 

  The initial state is:

  ```
  export const initialState: State = {
  user: undefined,
  signedInState: SignedInState.INIT,
  signedUpState: SignedUpState.INIT,
  signInErrorMessage: undefined,
  signUpErrorMessage: undefined,
};
  ```

### List of actions

  The actions/events used to regenerate the state are:

  * SIGNIN
    Action that indicates a request from a user to be authenticated in the application.
    * Payload:
      User credentials
    * Effects:
      signIn$ is an effect that uses the provider authService to perform the authentication operation. It is the source of the events SIGNIN_OK and SIGNIN_NOK.
    * Reducer:
      ```
      {
          ...state,
          user: {
            password: action.payload.password,
            userName: action.payload.userName,
            email: action.payload.email,
          },
        };
      ```
  * SIGNIN_OK
   Event that notifies that the user has been properly authenticated
   * Reducer:
      ```
      {
        ...state,
        signedInState: SignedInState.SIGNEDINOK,
      };
      ``` 
  * SIGNIN_NOK
   Event that notifies an error in the authentication process
   * Payload:
      { error } // Error description
   * Reducer:
      ```
      {
        ...state,
        signedInState: SignedInState.SIGNEDINNOK,
        signInErrorMessage: action.payload.error,
      };
      ``` 
  * SIGNOUT
   Action that indicates a request from a user to close the session.
   * Effect:
    signOut$ is an effect that uses the provider authService to close the user sessión. 
   * Reducer:
      ```
      {
        ...state,
        user: undefined,
        signedInState: SignedInState.INIT,
        signInErrorMessage: undefined,
      };
      ```   
  * SIGNUP
   Action that indicates a request from a user to create an account in the application.
   * Payload: 
     User credentials
   * Effect:
     signUp$ is an effect that uses the provider authService to create a new user account. It is the source of the events SIGNUP_OK and SIGNUP_NOK.
   * Reducer:
      ```
      {
          ...state,
          user: {
            password: action.payload.password,
            userName: action.payload.userName,
            email: action.payload.email,
          },
        };
      ```   
   * SIGNUP_OK
   Event that notifies that the user account has been properly created
   * Reducer:
      ```
      {
        ...state,
        signedUpState: SignedUpState.SIGNEDUPOK,
      };
      ``` 
  * SIGNUP_NOK
   Event that notifies an error in the account creation process
   * Payload:
      { error } // Error description
   * Reducer:
      ```
      {
        ...state,
        signedUpState: SignedUpState.SIGNEDUPNOK,
        signUpErrorMessage: action.payload.error,
      };
      ``` 

## Delivery Service Request

  The application provides the user with the functionality to upload messages and schedule its delivery to a recipient.

### State

  State element for user/session management is defined as:

  ```
  export enum MessageUploadState {
    INIT,
    LOADING,
    LOADED,
    LOADED_NOK,
  }

  export enum DeliveryServiceRequestState {
    INIT,
    PROCESSING,
    PROCESSED,
    PROCESSED_NOK,
    ABORTED,
  }

  export interface State {
  // Delivery that is being processes
  currentDelivery: Delivery | undefined;
  // State of message uploading operation
  messageUploadState: MessageUploadState;
  // Error message from uploading operation
  messageUploadError: string | undefined;
  // State of delivery service request
  deliveryServiceRequestState: DeliveryServiceRequestState;
  // Error message from delivery service request
  deliveryServiceRequestError: string | undefined;
}
  ``` 

  The initial state is:

  ```
  export const initialState: State = {
  currentDelivery: undefined,
  messageUploadState: MessageUploadState.INIT,
  messageUploadError: undefined,
  deliveryRequestState: DeliveryRequestState.INIT,
  deliveryRequestError: undefined,
};
  ```

### List of actions

  The actions/events used to regenerate the state are:

  * MESSAGE_UPLOAD_REQUESTED
    Action that requests the operation of uploading the message file.
    * Payload:
      Message and file information
    * Effects:
      mesageUpload$ is an effect that uses the provider messageUpload to upload the file to AWS infraestructure. It is the source of the events MESSAGE_UPLOAD_OK and MESSAGE_UPLOAD_NOK.
    * Reducer:
      ```
       {
        ...state,
        messageUploadState: MessageUploadState.LOADING,
      };
      ```

  * MESSAGE_UPLOADED
   Event that notifies that the message's file has been uploaded correctly
   * Reducer:
      ```
     {
        ...state,
        currentDelivery: {
          ...state.currentDelivery,
          message: {
            ...state.currentDelivery.message,
            location: action.payload.location,
          },
        },
        messageUploadState: MessageUploadState.LOADED,
        deliveryRequestState: DeliveryRequestState.READY,
      };
      ``` 

  * MESSAGE_UPLOADED_NOK
   Event that warns of an error while uploading the messages's file
   * Reducer:
      ```
    {
        ...state,
        messageUploadState: MessageUploadState.LOADED_NOK,
        messageUploadError: action.payload.error,
      };
      ``` 
  * DELIVERY_REQUESTED
    Action that requests the operation of requesting the scheduling of a delivery.
    * Payload:
      Delivery information
    * Effects:
      
    * Reducer:
      ```
       {
        ...state,
        deliveryRequestState: DeliveryRequestState.PROCESSING,
      };
      ```

  * DELIVERY_REQUEST_RESET
   Action that resets the delivery's state and informaction
   * Reducer:
      ```
      {
        ...initialState,
      };
     ``` 

  * DELIVERY_REQUEST_UPDATE_SENDER
   Action used to update the sender information of the delivery
   * Payload:
      Sender information
   * Reducer:
      ```
     {
          ...state,
          currentDelivery: {
              ...state.currentDelivery,
              sender: action.payload,
          },
        };
      ```
  * DELIVERY_REQUEST_UPDATE_RECIPIENT
   Action used to update the recipient information of the delivery
   * Payload:
      Recipient information
   * Reducer:
      ```
     {
          ...state,
          currentDelivery: {
              ...state.currentDelivery,
              recipient: action.payload,
          },
        };
      ```

  * DELIVERY_REQUEST_UPDATE_MESSAGE
   Action used to update the message information of the delivery
   * Payload:
      Message information
   * Reducer:
      ```
      {
          ...state,
          currentDelivery: {
              ...state.currentDelivery,
              message: action.payload,
          },
        };
      ```

  * DELIVERY_REQUEST_PROCESSED
   Event that informs of the correct delivery request processing
   * Reducer:
      ```
     {
        ...state,
        deliveryRequestState: DeliveryRequestState.PROCESSED,
      };
      ``` 

  * DELIVERY_REQUEST_PROCESSED_NOK
   Event that warns of an error while processing the delivery request
   * Reducer:
      ```
      {
        ...state,
        deliveryRequestState: DeliveryRequestState.PROCESSED_NOK,
        deliveryRequestError: action.payload.error,
      };
      ``` 