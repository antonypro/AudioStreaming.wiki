# Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`class `[`AudioStreamingLibCore`](#class_audio_streaming_lib_core) | The [AudioStreamingLibCore](#class_audio_streaming_lib_core) class is the bridge between your app and the internals of the AudioStreamingLib.
`class `[`AudioStreamingLibInfo`](#class_audio_streaming_lib_info) | The [AudioStreamingLibInfo](#class_audio_streaming_lib_info) class contains most settings of the library. This class replaces `StreamingInfo`.

# class `AudioStreamingLibCore` 

```
class AudioStreamingLibCore
  : public QObject
```  

The [AudioStreamingLibCore](#class_audio_streaming_lib_core) class is the bridge between your app and the internals of the AudioStreamingLib.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  explicit `[`AudioStreamingLibCore`](#class_audio_streaming_lib_core_1af5d1ea59ae5abaed376dd60ec1c7c075)`(QObject * parent)` | Creates the instance.
`public  `[`~AudioStreamingLibCore`](#class_audio_streaming_lib_core_1a994e16bc1b605fc2e8c44c1b2a12d2e2)`()` | Destroys the instance.
`{signal} public void `[`connected`](#class_audio_streaming_lib_core_1abe196a4253719a2f5da3e67fb2fd3c30)`(QHostAddress,QString)` | Tells that a new connection is done and inform the address and the ID.
`{signal} public void `[`connectedToServer`](#class_audio_streaming_lib_core_1ac63724578d16e936f09309268b371840)`(QByteArray)` | Tells that a connection with the WebServer is done and return the SHA-256 hash code of the server certificate.
`{signal} public void `[`disconnected`](#class_audio_streaming_lib_core_1a9128c1ad563d5ec2fc2620e837e10951)`(QHostAddress)` | Tells that are a client asking for permission to connect.
`{signal} public void `[`pending`](#class_audio_streaming_lib_core_1ac32f2b8eae2b3e12b91b70e6728a9416)`(QHostAddress,QString)` | Tells some peer was disconnected and the address.
`{signal} public void `[`webClientLoggedIn`](#class_audio_streaming_lib_core_1aedc93b53f095e1b76b49f48298634724)`()` | Client successfully logged to server.
`{signal} public void `[`webClientWarning`](#class_audio_streaming_lib_core_1a7c1160593733ea7b240a3acdab87ac92)`(QString)` | Warning gave by server.
`{signal} public void `[`inputData`](#class_audio_streaming_lib_core_1acf3962bceaf47f648edd306ca8d72d4f)`(QByteArray)` | Receive the input data if callback mode is enabled.
`{signal} public void `[`veryInputData`](#class_audio_streaming_lib_core_1a37f5d5a0e02d4786bc888723a5a39632)`(QByteArray)` | Receive the input data if *setGetAudioEnabled()* mode is enabled. No need to feedback.
`{signal} public void `[`outputData`](#class_audio_streaming_lib_core_1a2ff503e3148bfd3fb06e4a0abfb7dc05)`(QByteArray)` | Receive the output data if callback mode is enabled.
`{signal} public void `[`veryOutputData`](#class_audio_streaming_lib_core_1a8cc3bcbb255ce8f1d2fb2d34f89c100d)`(QByteArray)` | Receive the output data if *setGetAudioEnabled()* mode is enabled. No need to feedback.
`{signal} public void `[`extraData`](#class_audio_streaming_lib_core_1adc516ef21cb3de3a3a5a33b845cadffe)`(QByteArray)` | Receive the extra data.
`{signal} public void `[`inputLevel`](#class_audio_streaming_lib_core_1ae21fe0e8c4b0afd7d008c584b327d31d)`(float)` | Input level as float in range 0 to 1.0.
`{signal} public void `[`outputLevel`](#class_audio_streaming_lib_core_1a057b2c924f7133c69c184ae4bb3124e3)`(float)` | Output level as float in range 0 to 1.0.
`{signal} public void `[`adjustSettings`](#class_audio_streaming_lib_core_1a820267e8eeff2871698443175654352a)`()` | The audio settings is ready to being used.
`{signal} public void `[`extraDataWritten`](#class_audio_streaming_lib_core_1aaada48a7e8249fbba0ed92cf25b858d5)`()` | SIGNAL used to tell that the all peers have called *[writeExtraDataResult()](#class_audio_streaming_lib_core_1af926b91f7436015ce06e8eaf36d4577a)*.
`{signal} public void `[`finished`](#class_audio_streaming_lib_core_1a4fa60c376beb24b0c073b8189a843b56)`()` | The library has stopped.
`{signal} public void `[`commandXML`](#class_audio_streaming_lib_core_1a1e9388d9d87298d63fff77070bf4caa1)`(QByteArray)` | Got an XML command from WebServer.
`{signal} public void `[`warning`](#class_audio_streaming_lib_core_1a07b23a13cd7dd3eec97d3c0edafcaae8)`(QString)` | The library has generated a warning, but not stopped.
`{signal} public void `[`error`](#class_audio_streaming_lib_core_1a9fd8ad0a112fe734602388792f791c93)`(QString)` | The library has stopped due to an error.
`{slot} public bool `[`start`](#class_audio_streaming_lib_core_1a03dccda2112a2476ca1d684865382aeb)`(const `[`AudioStreamingLibInfo`](#class_audio_streaming_lib_info)` & streaming_info)` | Initialize the library with the given *[AudioStreamingLibInfo](#class_audio_streaming_lib_info)* settings.
`{slot} public void `[`stop`](#class_audio_streaming_lib_core_1aa4662f0b655ccc4036bdfbd577037298)`()` | Stops the library, note that is called by destructor.
`{slot} public bool `[`isRunning`](#class_audio_streaming_lib_core_1a01160a2dd04b564fcb76e8c994c48e61)`()` | Verify if library is currently running.
`{slot} public void `[`changeInputDevice`](#class_audio_streaming_lib_core_1a2aaa78c218c5b68bd43e1e24f6f2423c)`(const QAudioDeviceInfo & dev_info)` | If some input device is already running, change the input device to `dev_info`.
`{slot} public void `[`changeOutputDevice`](#class_audio_streaming_lib_core_1a3e3855e0f5a0b42153703f2fbb90d432)`(const QAudioDeviceInfo & dev_info)` | If some output device is already running, change the output device to `dev_info`.
`{slot} public DiscoverClient * `[`discoverInstance`](#class_audio_streaming_lib_core_1aef6c2f05fc0075568598913ef93ee33f)`(int time_to_destroy)` | Create an instance of a class for searching peers on local network and returns a pointer to this instance.
`{slot} public void `[`listen`](#class_audio_streaming_lib_core_1af41fa145fc7599e095a63b449126d404)`(quint16 port,bool auto_accept,const QByteArray & password,int max_connections)` | Start listening state
`{slot} public void `[`connectToHost`](#class_audio_streaming_lib_core_1a978ba8a79af98f0febd4275a892e59e7)`(const QString & host,quint16 port,const QByteArray & password)` | Starts the connection with the given host, port, and password if in Encrypted mode.
`{slot} public void `[`writeCommandXML`](#class_audio_streaming_lib_core_1a06be1e1e77ccdafec6df6fac7df9279f)`(const QByteArray & XML)` | Write command to WebServer in XML format.
`{slot} public void `[`connectToPeer`](#class_audio_streaming_lib_core_1a756e03bea51cfdbf5fab14a7ed4224a5)`(const QString & ID)` | Asks the WebServer to start a conversation with the specified ID.
`{slot} public void `[`disconnectFromPeer`](#class_audio_streaming_lib_core_1abb21b12866f75338ae70ad94de841987)`()` | Disconnect from conversation with peer.
`{slot} public void `[`acceptConnection`](#class_audio_streaming_lib_core_1a65fa360ac04561a63203a6376f8455dc)`()` | Accept new pending connection in response to *[pending()](#class_audio_streaming_lib_core_1ac32f2b8eae2b3e12b91b70e6728a9416)* SIGNAL.
`{slot} public void `[`rejectConnection`](#class_audio_streaming_lib_core_1a77f4c0d1dc1d7e6a7733c40fa05443a9)`()` | Reject new pending connection in response to *[pending()](#class_audio_streaming_lib_core_1ac32f2b8eae2b3e12b91b70e6728a9416)* SIGNAL.
`{slot} public void `[`acceptSslCertificate`](#class_audio_streaming_lib_core_1a0fc59801032e4d6bb2633c17ff7839bd)`()` | Accepts the certificate gave by WebServer.
`{slot} public void `[`writeExtraData`](#class_audio_streaming_lib_core_1ad4b788192b9b43be94fbc961f3db8c91)`(const QByteArray & data)` | Writes extra data from server to all connections or from client to server.
`{slot} public void `[`writeExtraDataResult`](#class_audio_streaming_lib_core_1af926b91f7436015ce06e8eaf36d4577a)`()` | Tells to another side of connection that the extra data was received and the client or server is ready to receive more.
`{slot} public void `[`inputDataBack`](#class_audio_streaming_lib_core_1a5c4be7b8585abbea38513d72d32d05d2)`(const QByteArray & data)` | If callback mode is enabled this function is used to feed back the input with data.
`{slot} public void `[`outputDataBack`](#class_audio_streaming_lib_core_1a70a86b7d841484864752e1d4d071171d)`(const QByteArray & data)` | If callback mode is enabled this function is used to feed back the output with data.
`{slot} public bool `[`isInputMuted`](#class_audio_streaming_lib_core_1a8431f4672e6b41c9d325658f620e4f67)`()` | Tells if input audio is currently muted.
`{slot} public void `[`setInputMuted`](#class_audio_streaming_lib_core_1a3b067896f2e4f18dc56e81ce08f533aa)`(bool mute)` | Mute the audio input.
`{slot} public int `[`volume`](#class_audio_streaming_lib_core_1ac9cf9fe9907e14625b6301c9987d449b)`()` | Returns the current output volume.
`{slot} public void `[`setVolume`](#class_audio_streaming_lib_core_1a3e7f6711514e395cb6a45d6975d991c1)`(int volume)` | Set the output volume with 0 as mute and 100 the loudest volume with attenuation and 150 with attenuation ignored.
`{slot} public `[`AudioStreamingLibInfo`](#class_audio_streaming_lib_info)` `[`audioStreamingLibInfo`](#class_audio_streaming_lib_core_1a99340dc5cc72679aec6c63e557eb2ae6)`()` | Returns a copy of current state of the *[AudioStreamingLibInfo](#class_audio_streaming_lib_info)* class.
`{slot} public QList< QHostAddress > `[`connectionsList`](#class_audio_streaming_lib_core_1a942a7595f7923f23b7f325207a7c2e94)`()` | Returns a list of connected clients only useful in server mode.
`{slot} public bool `[`isReadyToWriteExtraData`](#class_audio_streaming_lib_core_1a5adcf441aa13faa6b2a4d659293bef9a)`()` | Tell if writeExtraDataResult was called by all clients or by server and it's ready for subsequent extra data.
`{slot} public QAudioFormat `[`audioFormat`](#class_audio_streaming_lib_core_1ae4fe05867863a9f7391908fd294722ef)`()` | Function to query the audio format used after the re sampler and used with Opus codec, if not using Opus, this will be always the same as *[inputAudioFormat()](#class_audio_streaming_lib_core_1ae653ea1b3975dae07ff3451924af13d1)*.
`{slot} public QAudioFormat `[`inputAudioFormat`](#class_audio_streaming_lib_core_1ae653ea1b3975dae07ff3451924af13d1)`()` | Function to query the audio format used to feed the input data, may be different than *[audioFormat()](#class_audio_streaming_lib_core_1ae4fe05867863a9f7391908fd294722ef)* if using Opus codec.

## Members

#### `public  explicit `[`AudioStreamingLibCore`](#class_audio_streaming_lib_core_1af5d1ea59ae5abaed376dd60ec1c7c075)`(QObject * parent)` 

Creates the instance.

#### `public  `[`~AudioStreamingLibCore`](#class_audio_streaming_lib_core_1a994e16bc1b605fc2e8c44c1b2a12d2e2)`()` 

Destroys the instance.

#### `{signal} public void `[`connected`](#class_audio_streaming_lib_core_1abe196a4253719a2f5da3e67fb2fd3c30)`(QHostAddress,QString)` 

Tells that a new connection is done and inform the address and the ID.

#### `{signal} public void `[`connectedToServer`](#class_audio_streaming_lib_core_1ac63724578d16e936f09309268b371840)`(QByteArray)` 

Tells that a connection with the WebServer is done and return the SHA-256 hash code of the server certificate.

#### `{signal} public void `[`disconnected`](#class_audio_streaming_lib_core_1a9128c1ad563d5ec2fc2620e837e10951)`(QHostAddress)` 

Tells that are a client asking for permission to connect.

Answer calling *[acceptConnection()](#class_audio_streaming_lib_core_1a65fa360ac04561a63203a6376f8455dc)* to accept or *[rejectConnection()](#class_audio_streaming_lib_core_1a77f4c0d1dc1d7e6a7733c40fa05443a9)* to reject.

#### `{signal} public void `[`pending`](#class_audio_streaming_lib_core_1ac32f2b8eae2b3e12b91b70e6728a9416)`(QHostAddress,QString)` 

Tells some peer was disconnected and the address.

#### `{signal} public void `[`webClientLoggedIn`](#class_audio_streaming_lib_core_1aedc93b53f095e1b76b49f48298634724)`()` 

Client successfully logged to server.

#### `{signal} public void `[`webClientWarning`](#class_audio_streaming_lib_core_1a7c1160593733ea7b240a3acdab87ac92)`(QString)` 

Warning gave by server.

#### `{signal} public void `[`inputData`](#class_audio_streaming_lib_core_1acf3962bceaf47f648edd306ca8d72d4f)`(QByteArray)` 

Receive the input data if callback mode is enabled.

**Note:** Remember that you need to feedback the data by calling *[inputDataBack()](#class_audio_streaming_lib_core_1a5c4be7b8585abbea38513d72d32d05d2)*.

#### `{signal} public void `[`veryInputData`](#class_audio_streaming_lib_core_1a37f5d5a0e02d4786bc888723a5a39632)`(QByteArray)` 

Receive the input data if *setGetAudioEnabled()* mode is enabled. No need to feedback.

#### `{signal} public void `[`outputData`](#class_audio_streaming_lib_core_1a2ff503e3148bfd3fb06e4a0abfb7dc05)`(QByteArray)` 

Receive the output data if callback mode is enabled.

**Note:** Remember that you need to feedback the data by calling *[outputDataBack()](#class_audio_streaming_lib_core_1a70a86b7d841484864752e1d4d071171d)* if you configured to play audio.

#### `{signal} public void `[`veryOutputData`](#class_audio_streaming_lib_core_1a8cc3bcbb255ce8f1d2fb2d34f89c100d)`(QByteArray)` 

Receive the output data if *setGetAudioEnabled()* mode is enabled. No need to feedback.

This SIGNAL returns audio data immediately before volume is applied to samples and the audio being played.

#### `{signal} public void `[`extraData`](#class_audio_streaming_lib_core_1adc516ef21cb3de3a3a5a33b845cadffe)`(QByteArray)` 

Receive the extra data.

#### `{signal} public void `[`inputLevel`](#class_audio_streaming_lib_core_1ae21fe0e8c4b0afd7d008c584b327d31d)`(float)` 

Input level as float in range 0 to 1.0.

#### `{signal} public void `[`outputLevel`](#class_audio_streaming_lib_core_1a057b2c924f7133c69c184ae4bb3124e3)`(float)` 

Output level as float in range 0 to 1.0.

#### `{signal} public void `[`adjustSettings`](#class_audio_streaming_lib_core_1a820267e8eeff2871698443175654352a)`()` 

The audio settings is ready to being used.

To get the settings call *[audioFormat()](#class_audio_streaming_lib_core_1ae4fe05867863a9f7391908fd294722ef)* and *[inputAudioFormat()](#class_audio_streaming_lib_core_1ae653ea1b3975dae07ff3451924af13d1)*.

#### `{signal} public void `[`extraDataWritten`](#class_audio_streaming_lib_core_1aaada48a7e8249fbba0ed92cf25b858d5)`()` 

SIGNAL used to tell that the all peers have called *[writeExtraDataResult()](#class_audio_streaming_lib_core_1af926b91f7436015ce06e8eaf36d4577a)*.

#### `{signal} public void `[`finished`](#class_audio_streaming_lib_core_1a4fa60c376beb24b0c073b8189a843b56)`()` 

The library has stopped.

#### `{signal} public void `[`commandXML`](#class_audio_streaming_lib_core_1a1e9388d9d87298d63fff77070bf4caa1)`(QByteArray)` 

Got an XML command from WebServer.

#### `{signal} public void `[`warning`](#class_audio_streaming_lib_core_1a07b23a13cd7dd3eec97d3c0edafcaae8)`(QString)` 

The library has generated a warning, but not stopped.

#### `{signal} public void `[`error`](#class_audio_streaming_lib_core_1a9fd8ad0a112fe734602388792f791c93)`(QString)` 

The library has stopped due to an error.

Most times a description of the error is available, otherwise the error is empty.

#### `{slot} public bool `[`start`](#class_audio_streaming_lib_core_1a03dccda2112a2476ca1d684865382aeb)`(const `[`AudioStreamingLibInfo`](#class_audio_streaming_lib_info)` & streaming_info)` 

Initialize the library with the given *[AudioStreamingLibInfo](#class_audio_streaming_lib_info)* settings.

#### `{slot} public void `[`stop`](#class_audio_streaming_lib_core_1aa4662f0b655ccc4036bdfbd577037298)`()` 

Stops the library, note that is called by destructor.

#### `{slot} public bool `[`isRunning`](#class_audio_streaming_lib_core_1a01160a2dd04b564fcb76e8c994c48e61)`()` 

Verify if library is currently running.

#### `{slot} public void `[`changeInputDevice`](#class_audio_streaming_lib_core_1a2aaa78c218c5b68bd43e1e24f6f2423c)`(const QAudioDeviceInfo & dev_info)` 

If some input device is already running, change the input device to `dev_info`.

#### `{slot} public void `[`changeOutputDevice`](#class_audio_streaming_lib_core_1a3e3855e0f5a0b42153703f2fbb90d432)`(const QAudioDeviceInfo & dev_info)` 

If some output device is already running, change the output device to `dev_info`.

#### `{slot} public DiscoverClient * `[`discoverInstance`](#class_audio_streaming_lib_core_1aef6c2f05fc0075568598913ef93ee33f)`(int time_to_destroy)` 

Create an instance of a class for searching peers on local network and returns a pointer to this instance.

It will be auto deleted before `time_to_destroy` time elapsed(minimum accepted value 1000 ms), also calling the function while discover client instance is running will delete the instance and return a pointer to a new instance.

#### `{slot} public void `[`listen`](#class_audio_streaming_lib_core_1af41fa145fc7599e095a63b449126d404)`(quint16 port,bool auto_accept,const QByteArray & password,int max_connections)` 

Start listening state

Start listening state with the given port, auto accept connections choice, optional password and maximum connections (Walkie Talkie Server ignore this option and always accepts only one connection).

**Note:** this **must** be called **after** calling *[start()](#class_audio_streaming_lib_core_1a03dccda2112a2476ca1d684865382aeb)* with some server work mode option.

#### `{slot} public void `[`connectToHost`](#class_audio_streaming_lib_core_1a978ba8a79af98f0febd4275a892e59e7)`(const QString & host,quint16 port,const QByteArray & password)` 

Starts the connection with the given host, port, and password if in Encrypted mode.

Also used to connect to the WebServer.

**Note:** this **must** be called **after** calling *[start()](#class_audio_streaming_lib_core_1a03dccda2112a2476ca1d684865382aeb)* with some client work mode option.

#### `{slot} public void `[`writeCommandXML`](#class_audio_streaming_lib_core_1a06be1e1e77ccdafec6df6fac7df9279f)`(const QByteArray & XML)` 

Write command to WebServer in XML format.

#### `{slot} public void `[`connectToPeer`](#class_audio_streaming_lib_core_1a756e03bea51cfdbf5fab14a7ed4224a5)`(const QString & ID)` 

Asks the WebServer to start a conversation with the specified ID.

#### `{slot} public void `[`disconnectFromPeer`](#class_audio_streaming_lib_core_1abb21b12866f75338ae70ad94de841987)`()` 

Disconnect from conversation with peer.

**Note:** this does not disconnect you from the WebServer. And once time disconnected from some peer you can call or receive calling requests from another peer.

#### `{slot} public void `[`acceptConnection`](#class_audio_streaming_lib_core_1a65fa360ac04561a63203a6376f8455dc)`()` 

Accept new pending connection in response to *[pending()](#class_audio_streaming_lib_core_1ac32f2b8eae2b3e12b91b70e6728a9416)* SIGNAL.

#### `{slot} public void `[`rejectConnection`](#class_audio_streaming_lib_core_1a77f4c0d1dc1d7e6a7733c40fa05443a9)`()` 

Reject new pending connection in response to *[pending()](#class_audio_streaming_lib_core_1ac32f2b8eae2b3e12b91b70e6728a9416)* SIGNAL.

#### `{slot} public void `[`acceptSslCertificate`](#class_audio_streaming_lib_core_1a0fc59801032e4d6bb2633c17ff7839bd)`()` 

Accepts the certificate gave by WebServer.

#### `{slot} public void `[`writeExtraData`](#class_audio_streaming_lib_core_1ad4b788192b9b43be94fbc961f3db8c91)`(const QByteArray & data)` 

Writes extra data from server to all connections or from client to server.

#### `{slot} public void `[`writeExtraDataResult`](#class_audio_streaming_lib_core_1af926b91f7436015ce06e8eaf36d4577a)`()` 

Tells to another side of connection that the extra data was received and the client or server is ready to receive more.

#### `{slot} public void `[`inputDataBack`](#class_audio_streaming_lib_core_1a5c4be7b8585abbea38513d72d32d05d2)`(const QByteArray & data)` 

If callback mode is enabled this function is used to feed back the input with data.

#### `{slot} public void `[`outputDataBack`](#class_audio_streaming_lib_core_1a70a86b7d841484864752e1d4d071171d)`(const QByteArray & data)` 

If callback mode is enabled this function is used to feed back the output with data.

#### `{slot} public bool `[`isInputMuted`](#class_audio_streaming_lib_core_1a8431f4672e6b41c9d325658f620e4f67)`()` 

Tells if input audio is currently muted.

#### `{slot} public void `[`setInputMuted`](#class_audio_streaming_lib_core_1a3b067896f2e4f18dc56e81ce08f533aa)`(bool mute)` 

Mute the audio input.

#### `{slot} public int `[`volume`](#class_audio_streaming_lib_core_1ac9cf9fe9907e14625b6301c9987d449b)`()` 

Returns the current output volume.

#### `{slot} public void `[`setVolume`](#class_audio_streaming_lib_core_1a3e7f6711514e395cb6a45d6975d991c1)`(int volume)` 

Set the output volume with 0 as mute and 100 the loudest volume with attenuation and 150 with attenuation ignored.

#### `{slot} public `[`AudioStreamingLibInfo`](#class_audio_streaming_lib_info)` `[`audioStreamingLibInfo`](#class_audio_streaming_lib_core_1a99340dc5cc72679aec6c63e557eb2ae6)`()` 

Returns a copy of current state of the *[AudioStreamingLibInfo](#class_audio_streaming_lib_info)* class.

#### `{slot} public QList< QHostAddress > `[`connectionsList`](#class_audio_streaming_lib_core_1a942a7595f7923f23b7f325207a7c2e94)`()` 

Returns a list of connected clients only useful in server mode.

#### `{slot} public bool `[`isReadyToWriteExtraData`](#class_audio_streaming_lib_core_1a5adcf441aa13faa6b2a4d659293bef9a)`()` 

Tell if writeExtraDataResult was called by all clients or by server and it's ready for subsequent extra data.

#### `{slot} public QAudioFormat `[`audioFormat`](#class_audio_streaming_lib_core_1ae4fe05867863a9f7391908fd294722ef)`()` 

Function to query the audio format used after the re sampler and used with Opus codec, if not using Opus, this will be always the same as *[inputAudioFormat()](#class_audio_streaming_lib_core_1ae653ea1b3975dae07ff3451924af13d1)*.

#### `{slot} public QAudioFormat `[`inputAudioFormat`](#class_audio_streaming_lib_core_1ae653ea1b3975dae07ff3451924af13d1)`()` 

Function to query the audio format used to feed the input data, may be different than *[audioFormat()](#class_audio_streaming_lib_core_1ae4fe05867863a9f7391908fd294722ef)* if using Opus codec.

# class `AudioStreamingLibInfo` 

The [AudioStreamingLibInfo](#class_audio_streaming_lib_info) class contains most settings of the library. This class replaces `StreamingInfo`.

**Note:** You should not keep a copy of it, when needed request it by calling *audioStreamingLibInfo()* function of the *[AudioStreamingLibCore](#class_audio_streaming_lib_core)* class.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`AudioStreamingLibInfo`](#class_audio_streaming_lib_info_1a79b115435d8090b562c3d6c4035fc62e)`()` | Creates the instance and initialize variables.
`public inline void `[`setNegotiationString`](#class_audio_streaming_lib_info_1a56cf4fa18a859f5d58d84adc905225b8)`(const QByteArray & negotiation_string)` | Use this function to prevent conflicts of different applications accessing the library by the same port, search for servers conflicts are also avoided if set the negotiation string.
`public inline void `[`setID`](#class_audio_streaming_lib_info_1a59acd66a1cd507d1bf70212dfc829c85)`(const QString & id)` | ID is a friendly name that identifies you.
`public inline void `[`setWorkMode`](#class_audio_streaming_lib_info_1a0641697027a9600c0312f32ad19f213e)`(const StreamingWorkMode & work_mode)` | Sets the work mode of the library.
`public inline void `[`setTimeToBuffer`](#class_audio_streaming_lib_info_1aa5ecee9de1a85597fa8fef72cb076f0b)`(qint32 ms_time)` | Sets the output audio time to buffer. To play with the lowest delay set it to 0.
`public inline void `[`setInputDeviceType`](#class_audio_streaming_lib_info_1a587259cc764961e22a4a4352e15fa370)`(const AudioDeviceType & input_type)` | Define if using the internal audio input device, or ignore it and feed input with other data, most useful with callbacks enabled.
`public inline void `[`setOutputDeviceType`](#class_audio_streaming_lib_info_1adccbb924ae8da7a183315c0dab697d23)`(const AudioDeviceType & output_type)` | Define if using the internal audio output device, or ignore it and play output with other output device or not play it at all, also useful with callbacks enabled for recording audio without playing it.
`public inline void `[`setInputAudioFormat`](#class_audio_streaming_lib_info_1a000b0d2f5f4ffbe1fe29427daaaa900f)`(const QAudioFormat & format)` | Sets the audio input format.
`public inline void `[`setAudioFormat`](#class_audio_streaming_lib_info_1ab15100feb50912c48ef4fe534a231266)`(const QAudioFormat & format)` | Set the audio format after resampling if using Opus, otherwise equals to audio format.
`public inline void `[`setInputDeviceInfo`](#class_audio_streaming_lib_info_1a899ce93651c3d09a58faccbd2b5074d0)`(const QAudioDeviceInfo & dev_info)` | If using `LibraryAudioDevice` set the specific input device.
`public inline void `[`setOutputDeviceInfo`](#class_audio_streaming_lib_info_1adba36ae3f6a5b07223853e9e4bab8f7f)`(const QAudioDeviceInfo & dev_info)` | If using `LibraryAudioDevice` set the specific output device.
`public inline void `[`setOpusBitrate`](#class_audio_streaming_lib_info_1a1cd582c49733c8eedab7151a043589ce)`(int bitrate)` | Sets Opus bitrate, if not using Opus this value is undefined.
`public inline void `[`setCallBackEnabled`](#class_audio_streaming_lib_info_1a9683deac30e944f19f82eaf3535b868b)`(bool enable)` | Enable callback input and output audio data, you’ll receive the audio through the SIGNALS *inputData()* and *outputData()* and can process the audio and write the audio back with the functions *inputDataBack()* and *outputDataBack()*.
`public inline void `[`setGetAudioEnabled`](#class_audio_streaming_lib_info_1aac2586bb1236bcfdfea1a0d4785aeb61)`(bool enable)` | Enable get audio input and output, if using Opus returns input audio after resampler in the *veryInputData()* SIGNAL, and output audio immediately before play audio, in the *veryOutputData()* SIGNAL.
`public inline void `[`setListenAudioInputEnabled`](#class_audio_streaming_lib_info_1a8de58735a4a02534fdde23b5413c620b)`(bool enable)` | If enabled this route the input audio data to the output device, so you can listen what you are streaming.
`public inline void `[`setEncryptionEnabled`](#class_audio_streaming_lib_info_1a9d6f36b975dff5aff2d194b93eb127f0)`(bool enable)` | Sets if encryption is enabled or not, note that the OpenSsl must be available to successfully start an encrypted server or client.

## Members

#### `public inline  `[`AudioStreamingLibInfo`](#class_audio_streaming_lib_info_1a79b115435d8090b562c3d6c4035fc62e)`()` 

Creates the instance and initialize variables.

#### `public inline void `[`setNegotiationString`](#class_audio_streaming_lib_info_1a56cf4fa18a859f5d58d84adc905225b8)`(const QByteArray & negotiation_string)` 

Use this function to prevent conflicts of different applications accessing the library by the same port, search for servers conflicts are also avoided if set the negotiation string.

Note that the maximum value is 128 bytes.

#### `public inline void `[`setID`](#class_audio_streaming_lib_info_1a59acd66a1cd507d1bf70212dfc829c85)`(const QString & id)` 

ID is a friendly name that identifies you.

Note that the maximum length is 20.

#### `public inline void `[`setWorkMode`](#class_audio_streaming_lib_info_1a0641697027a9600c0312f32ad19f213e)`(const StreamingWorkMode & work_mode)` 

Sets the work mode of the library.

The possible values are:

```cpp
Undefined
BroadcastClient
BroadcastServer
WalkieTalkieClient
WalkieTalkieServer
WebClient
```

The default value is `Undefined`.

#### `public inline void `[`setTimeToBuffer`](#class_audio_streaming_lib_info_1aa5ecee9de1a85597fa8fef72cb076f0b)`(qint32 ms_time)` 

Sets the output audio time to buffer. To play with the lowest delay set it to 0.

**Note:** If you set a value lower than 10 ms it will be reduced to 0 internally.

#### `public inline void `[`setInputDeviceType`](#class_audio_streaming_lib_info_1a587259cc764961e22a4a4352e15fa370)`(const AudioDeviceType & input_type)` 

Define if using the internal audio input device, or ignore it and feed input with other data, most useful with callbacks enabled.

The possible values are:

```cpp
LibraryAudioDevice
CustomAudioDevice
```

The default is `LibraryAudioDevice`.

#### `public inline void `[`setOutputDeviceType`](#class_audio_streaming_lib_info_1adccbb924ae8da7a183315c0dab697d23)`(const AudioDeviceType & output_type)` 

Define if using the internal audio output device, or ignore it and play output with other output device or not play it at all, also useful with callbacks enabled for recording audio without playing it.

The possible values are:

```cpp
LibraryAudioDevice
CustomAudioDevice
```

The default is `LibraryAudioDevice`.

#### `public inline void `[`setInputAudioFormat`](#class_audio_streaming_lib_info_1a000b0d2f5f4ffbe1fe29427daaaa900f)`(const QAudioFormat & format)` 

Sets the audio input format.

Only use if in server mode, in client mode it will be got by the server.

#### `public inline void `[`setAudioFormat`](#class_audio_streaming_lib_info_1ab15100feb50912c48ef4fe534a231266)`(const QAudioFormat & format)` 

Set the audio format after resampling if using Opus, otherwise equals to audio format.

**DO NOT** change this setting, it will be automatically filled in client/server modes based on input audio format.

#### `public inline void `[`setInputDeviceInfo`](#class_audio_streaming_lib_info_1a899ce93651c3d09a58faccbd2b5074d0)`(const QAudioDeviceInfo & dev_info)` 

If using `LibraryAudioDevice` set the specific input device.

#### `public inline void `[`setOutputDeviceInfo`](#class_audio_streaming_lib_info_1adba36ae3f6a5b07223853e9e4bab8f7f)`(const QAudioDeviceInfo & dev_info)` 

If using `LibraryAudioDevice` set the specific output device.

#### `public inline void `[`setOpusBitrate`](#class_audio_streaming_lib_info_1a1cd582c49733c8eedab7151a043589ce)`(int bitrate)` 

Sets Opus bitrate, if not using Opus this value is undefined.

#### `public inline void `[`setCallBackEnabled`](#class_audio_streaming_lib_info_1a9683deac30e944f19f82eaf3535b868b)`(bool enable)` 

Enable callback input and output audio data, you’ll receive the audio through the SIGNALS *inputData()* and *outputData()* and can process the audio and write the audio back with the functions *inputDataBack()* and *outputDataBack()*.

#### `public inline void `[`setGetAudioEnabled`](#class_audio_streaming_lib_info_1aac2586bb1236bcfdfea1a0d4785aeb61)`(bool enable)` 

Enable get audio input and output, if using Opus returns input audio after resampler in the *veryInputData()* SIGNAL, and output audio immediately before play audio, in the *veryOutputData()* SIGNAL.

#### `public inline void `[`setListenAudioInputEnabled`](#class_audio_streaming_lib_info_1a8de58735a4a02534fdde23b5413c620b)`(bool enable)` 

If enabled this route the input audio data to the output device, so you can listen what you are streaming.

**Note:** this function have effect only in `BroadcastServer` mode!

#### `public inline void `[`setEncryptionEnabled`](#class_audio_streaming_lib_info_1a9d6f36b975dff5aff2d194b93eb127f0)`(bool enable)` 

Sets if encryption is enabled or not, note that the OpenSsl must be available to successfully start an encrypted server or client.

Generated by [Moxygen](https://sourcey.com/moxygen)