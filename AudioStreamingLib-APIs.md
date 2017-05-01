# AudioStreamingLib APIs

## Signals:

    void connected(QHostAddress,Qstring)

Tells that a new connection is done and inform the address and the ID.

***
    void disconnected(QHostAddress)

Tells some peer was disconnected and the address.

***
    void pending(QHostAddress,Qstring)

Tells that are a client asking for permission to connect.
Answer calling `acceptConnection` to accept or `rejectConnection` to reject.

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
    void error(QString)

The library has stopped due to a error, most times a description of the error is available, otherwise the error is empty.

***
## Public:

    explicit AudioStreamingLibCore(QObject *parent = 0)

Creates the instance.

***
    ~AudioStreamingLibCore()

Destroys the instance.

***
    static bool generateAsymmetricKeys(QByteArray *private_key, QByteArray *public_key)

Static function to create asymmetric keys needed by `setKeys`.

***
## Public Slots:

    bool start(const StreamingInfo &streaming_info)

Initialize the library with the given `StreamingInfo` settings.  

***
    void stop()

Stops the library, note that is called by destructor.  

***
    bool isRunning() const

Verify if library is currently running.  

***
    DiscoverClient *discoverInstance()

Create an instance of class for searching peers on local network and returns a pointer to it. It will be auto deleted before one second, also calling the function while discover client instance is running will delete the instance and return a pointer to a new instance.

***
    void setKeys(const QByteArray &private_key, const QByteArray &public_key)

Sets the public and private key for Ssl connection, only needed in server mode.

**Note:** this **must** be called **after** calling `start` and **before** calling `listen`, and with the Ssl option enabled.

***
    void listen(quint16 port, bool auto_accept = true, const QByteArray &password = QByteArray(), int max_connections = 30)

Start listening state with the given port, auto accept connections choice, optional password and maximum connections (Walkie Talkie Server ignore this option and always accepts only one connection).

**Note:** this **must** be called **after** calling `start` with some server work mode option.

***
    void connectToHost(const QString &host, quint16 port, const QByteArray &password = QByteArray())
    
Starts the connection with the given host, port, and password if in Ssl mode.

**Note:** this **must** be called **after** calling `start` with some client work mode option.

***
    void acceptConnection()

Accept new pending connection in response to `pending` SIGNAL.

***
    void rejectConnection()

Reject new pending connection in response to `pending` SIGNAL.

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
    bool isInputMuted() const

Tells if input audio is currently muted.

***
    void setInputMuted(bool mute)

Mute the audio input.

***
    int volume() const

Returns the current output volume.

***
    void setVolume(int volume)

Set the output volume with 0 as mute and 100 the loudest volume.

***
    StreamingInfo streamingInfo() const

Returns a copy of current state of the `StreamingInfo` class.

***
    QList<QHostAddress> connectionsList() const

Returns a list of connected clients only useful in server mode.

***
    bool isReadyToWriteExtraData() const

Tell if writeExtraDataResult was called by all clients or by server and it's ready for subsequent arbitrary data.

***
    QAudioFormat audioFormat() const

Function to query the audio format used after the resampler and used with Opus codec, if not using Opus, this will be always the same as `inputAudioFormat`.

***
    QAudioFormat inputAudioFormat() const

Function to query the audio format used to feed the input data, may be different than `audioFormat` if using Opus codec.