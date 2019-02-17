# AudioStreamingLib APIs

## Signals:

    void connected(QHostAddress,QString)

Tells that a new connection is done and inform the address and the ID.

***
    void connectedToServer(QByteArray)

Tells that a connection with the WebServer is done and return the SHA-256 hash code of the server certificate.

***
    void disconnected(QHostAddress)

Tells some peer was disconnected and the address.

***
    void pending(QHostAddress,QString)

Tells that are a client asking for permission to connect.
Answer calling `acceptConnection` to accept or `rejectConnection` to reject.

***
    void webClientLoggedIn()

Client successfully logged to server.

***
    void webClientWarning(QString)

Warning gave by server.

***
    void inputData(QByteArray)

Receive the input data if callback mode is enabled.

**Note:** Remember that you need to feedback the data by calling `inputDataBack`

***
    void veryInputData(QByteArray)

Receive the input data if `setGetAudioEnabled` mode is enabled. No need to feedback.

***
    void outputData(QByteArray)

Receive the output data if callback mode is enabled.

**Note:** Remember that you need to feedback the data by calling `outputDataBack` if you configured to play audio.

***
    void veryOutputData(QByteArray)

Receive the output data if `setGetAudioEnabled` mode is enabled. No need to feedback.

This SIGNAL returns audio data immediately before volume is applied to samples and the audio being played. 

***
    void extraData(QByteArray)

Receive the extra data.

***
    void inputLevel(qreal)

Input level as float in range 0 to 1.0.

***
    void outputLevel(qreal)

Output level as float in range 0 to 1.0.

***
    void adjustSettings()

The audio settings is ready to being used, to get the settings call `audioFormat` and `inputAudioFormat`.

***
    void extraDataWritten()

SIGNAL used to tell that the all peers have called `writeExtraDataResult`.

***
    void finished()

The library has stopped.

***
	void commandXML(QByteArray)

Got a XML command from WebServer.

***
    void error(QString)

The library has stopped due to an error, most times a description of the error is available, otherwise the error is empty.

***
## Public:

    explicit AudioStreamingLibCore(QObject *parent = nullptr)

Creates the instance.

***
    ~AudioStreamingLibCore()

Destroys the instance.

***
    static qint64 timeToSize(qint64 ms_time, int channel_count, int sample_size, int sample_rate)
	
Returns the size in bytes of the audio time. Given channel count, sample size and sample rate.
	
***
    static qint64 timeToSize(qint64 ms_time, const QAudioFormat &format)
	
Returns the size in bytes of the audio time. Given `QAudioFormat`.
	
***
    static qint64 sizeToTime(qint64 bytes, int channel_count, int sample_size, int sample_rate)
	
Returns the time of audio in ms of the audio size in bytes.	
	
***
    static qint64 sizeToTime(qint64 bytes, const QAudioFormat &format)
	
Returns the time of audio in ms of the audio size in bytes.	
	
***
    static QByteArray convertFloatToInt16(const QByteArray &data)
	
Helper function to convert float samples to signed integer 16 bits samples.	
	
***
    static QByteArray convertInt16ToFloat(const QByteArray &data)
	
Helper function to convert signed integer 16 bits samples to float samples.	
	
***

    static QByteArray mixFloatAudio(const QByteArray &data1, const QByteArray &data2)
	
Helper function to mix the two float audio data into one data.
	
***

    static QString EigenInstructionsSet()	
    
Get the current Eigen instructions set.
	
***
## Public Slots:

    bool start(const StreamingInfo &streaming_info)

Initialize the library with the given `StreamingInfo` settings.  

***
    void stop()

Stops the library, note that is called by destructor.  

***
    bool isRunning()

Verify if library is currently running.  

***
    DiscoverClient *discoverInstance()

Create an instance of class for searching peers on local network and returns a pointer to it. It will be auto deleted before one second, also calling the function while discover client instance is running will delete the instance and return a pointer to a new instance.

***
    void listen(quint16 port, bool auto_accept = true, const QByteArray &password = QByteArray(), int max_connections = 30)

Start listening state with the given port, auto accept connections choice, optional password and maximum connections (Walkie Talkie Server ignore this option and always accepts only one connection).

**Note:** this **must** be called **after** calling `start` with some server work mode option.

***
    void connectToHost(const QString &host, quint16 port, const QByteArray &password = QByteArray())
    
Starts the connection with the given host, port, and password if in Ssl mode. 

Also used to connect to the WebServer.

**Note:** this **must** be called **after** calling `start` with some client work mode option.

***
    void writeCommandXML(const QByteArray &XML)
    
Write command to WebServer in XML format.

***
    void connectToPeer(const QString &ID)
    
Asks the WebServer to start a conversation with the specified ID.

***
    void disconnectFromPeer()
    
Disconnect from conversation with peer.

**Note:** this does not disconnect you from the WebServer. And once time disconnected from some peer you can call or receive calling requests from another peer.

***
    void acceptConnection()

Accept new pending connection in response to `pending` SIGNAL.

***
    void rejectConnection()

Reject new pending connection in response to `pending` SIGNAL.

***
    void acceptSslCertificate()

Accepts the certificate gave by WebServer.

***
    void writeExtraData(const QByteArray &data)

Writes arbitrary data from server to all connections or from client to server.

***
    void writeExtraDataResult()

Tells to another side of connection that the arbitrary data was received and the client or server is ready to receive more.

***
    void inputDataBack(const QByteArray &data)

If callback mode is enabled this function is used to feed back the input with data.

***
    void outputDataBack(const QByteArray &data)

If callback mode is enabled this function is used to feed back the output with data.

***
    bool isInputMuted()

Tells if input audio is currently muted.

***
    void setInputMuted(bool mute)

Mute the audio input.

***
    int volume()

Returns the current output volume.

***
    void setVolume(int volume)

Set the output volume with 0 as mute and 100 the loudest volume.

***
    StreamingInfo streamingInfo()

Returns a copy of current state of the `StreamingInfo` class.

***
    QList<QHostAddress> connectionsList()

Returns a list of connected clients only useful in server mode.

***
    bool isReadyToWriteExtraData()

Tell if writeExtraDataResult was called by all clients or by server and it's ready for subsequent arbitrary data.

***
    QAudioFormat audioFormat()

Function to query the audio format used after the re sampler and used with Opus codec, if not using Opus, this will be always the same as `inputAudioFormat`.

***
    QAudioFormat inputAudioFormat()

Function to query the audio format used to feed the input data, may be different than `audioFormat` if using Opus codec.
