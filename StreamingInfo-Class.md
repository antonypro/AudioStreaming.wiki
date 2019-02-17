# StreamingInfo Class

The StreamingInfo Class contains most settings of the library, and you should not keep a copy of it, when needed request it by calling `streamingInfo` function.

## Functions:

***
    void setNegotiationString(const QByteArray &negotiation_string)

Use this function to prevent conflicts of different applications accessing the library by the same port, search for servers conflicts are also avoided if set the negotiation string.

Note that the maximum value is 128 bytes.

***
    void setID(const QString &id)

ID is a friendly name that identifies you.

Note that the maximum length is 20.
 
***
    void setWorkMode(const StreamingWorkMode &work_mode)

Sets the work mode of the library.

The possible values are:

    Undefined,
    BroadcastClient,
    BroadcastServer,
    WalkieTalkieClient,
    WalkieTalkieServer,
    WebClient

The default value is Undefined.

***
    void setTimeToBuffer(qint32 ms_time)

Sets the output audio time to buffer. To play with the lowest delay set it to 0. 

**Note:** If you set a value lower than 10 ms it will be reduced to 0 internally.

***
    void setInputDeviceType(const AudioDeviceType &input_type)

Define if using the internal audio input device, or ignore it and feed input with other data, most useful with callbacks enabled.

The possible values are:

    LibraryAudioDevice,
    CustomAudioDevice

The default is `LibraryAudioDevice`.

***
    void setOutputDeviceType(const AudioDeviceType &output_type)
 
Define if using the internal audio output device, or ignore it and play output with other output device or not play it at all, also useful with callbacks enabled for recording audio without playing it.

The possible values are:

    LibraryAudioDevice,
    CustomAudioDevice

The default is `LibraryAudioDevice`.

***
    void setInputAudioFormat(const QAudioFormat &format)

Sets the audio input format.

Only use if in server mode, in client mode it will be got by the server.

***
    void setAudioFormat(const QAudioFormat &format)

Set the audio format after resampling if using Opus, otherwise equals to audio format.

**DO NOT** change this setting, it will be automatically filled in client/server modes based on input audio format.

***
    void setInputDeviceInfo(const QAudioDeviceInfo &dev_info)

If using `LibraryAudioDevice` set the specific input device.

***
    void setOutputDeviceInfo(const QAudioDeviceInfo &dev_info)

If using `LibraryAudioDevice` set the specific output device.

***
    void setOpusBitrate(int bitrate)

Sets Opus bitrate, if not using Opus it does nothing.

***
    void setCallBackEnabled(bool enable)

Enable callback input and output audio data, you’ll receive the audio through the SIGNALS `inputData` and `outputData` and can process the audio and write the audio back with the functions `inputDataBack` and `outputDataBack`.

***
    void setGetAudioEnabled(bool enable)

Enable get audio input and output, if using Opus returns input audio after resampler in the `veryInputData` SIGNAL, and output audio immediately before play audio, in the `veryOutputData` SIGNAL.

***
    void setListenAudioInputEnabled(bool enable)

If enabled this route the input audio data to the output device, so you can listen what you are streaming.

**Note:** this function have effect only in `BroadcastServer` mode!

***
    void setEncryptionEnabled(bool enable)

Sets if encryption is enabled or not, note that the OpenSsl must be available to successfully start a encrypted server or client.

**Note:** this function replaces the `setSslEnabled` function.
