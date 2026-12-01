# Audio Input

Flax supports reading input audio from microphone devices. It can be used by music games or for in-game voice chat functionality.

Supported platforms: Windows, Linux, Android, Mac, iOS, and Web. Certain platforms might have additional requirements or restrictions on audio reading. For example, Android apps needs to declare `android.permission.RECORD_AUDIO` permission in order to access device microphone.

## API

* `Audio.OpenInput` - opens the input device for capturing audio from the microphone.
* `Audio.CloseInput` - closes the input device to end capturing audio from the microphone.
* `Audio.InputRead` - event called when input audio data is read from the microphone. To control recording use OpenInput/CloseInput methods. Provided arguments are: audio data format and raw samples bytes.

## Example

The example script below creates a button (or uses `G` key when using C++ version) to toggle recording microphone audio. Recorded audio is then played to showcase the audio data processing. Use log to observe script logic.

# [C#](#tab/code-csharp)
```cs
using System.Collections.Generic;
using FlaxEngine;
using FlaxEngine.GUI;

namespace Game;

/// <summary>
/// Audio Mic Playback script.
/// </summary>
public class AudioMicPlayback : Script
{
    private Button _button;
    private List<byte> _buffer;
    private AudioDataInfo _format;
    private bool _recording;

    /// <inheritdoc/>
    public override void OnStart()
    {
        // Create button to start recording from mic
        _button = new Button
        {
            Text = "Click to record mic",
            TextColor = Color.White,
            Size = new Float2(200, 50),
            Parent = RootControl.GameRoot,
        };
        _button.SetAnchorPreset(AnchorPresets.MiddleCenter, false);
        _button.Clicked += OnButtonClicked;
        _buffer = new List<byte>();
        _format = new AudioDataInfo();
    }

    /// <inheritdoc/>
    public override void OnDestroy()
    {
        // Cleanup
        _button.Dispose();
        _button = null;
        _buffer = null;
        if (_recording)
        {
            _recording = false;
            Audio.InputRead -= OnInputRead;
            Audio.CloseInput();
        }
    }

    private void OnButtonClicked()
    {
        // Toggle recording
        if (_recording)
        {
            Debug.Log("Stop recording");
            Audio.InputRead -= OnInputRead;
            Audio.CloseInput();
        }
        else
        {
            Debug.Log("Start recording");
            if (Audio.OpenInput())
            {
                Debug.LogError("Failed to open audio input");
                _button.Text = "Failed to open audio input";
                _button.TextColor = Color.Yellow;
                return;
            }
            _buffer.Clear();
            Audio.InputRead += OnInputRead;
        }
        _recording = !_recording;

        // Update UI
        if (_recording)
        {
            _button.Text = "Click to stop recording";
            _button.TextColor = Color.Red;
        }
        else
        {
            _button.Text = "Click to record mic";
            _button.TextColor = Color.White;
        }

        // If we have recorded data, create an audio clip and play it
        if (!_recording && _buffer.Count > 0)
        {
            Debug.Log($"Playing recorded audio ({_format.Length}s, {_buffer.Count} samples, {_format.SampleRate} Hz)");
            var clip = Content.CreateVirtualAsset<AudioClip>();
            clip.Init(_format, _buffer.ToArray());
            var source = new AudioSource
            {
                Name = "Mic Playback",
                PlayOnStart = true,
                IsLooping = false,
                Clip = clip
            };
            Level.SpawnActor(source);
            Destroy(source, _format.Length);
            _format = new AudioDataInfo();
            _buffer.Clear();
        }
    }

    private void OnInputRead(AudioDataInfo format, byte[] samples)
    {
        if (_buffer == null)
            return;
        if (_buffer.Count == 0)
            _format = format;
        else
            _format.NumSamples += format.NumSamples;
        _buffer.AddRange(samples);
    }
}
```
# [C++](#tab/code-cpp)
```cpp
// .h
#include "Engine/Scripting/Script.h"
#include "Engine/Core/Collections/Array.h"
#include "Engine/Audio/Types.h"

/// <summary>
/// Audio Mic Playback script.
/// </summary>
API_CLASS() class GAME_API AudioMicPlayback : public Script
{
    API_AUTO_SERIALIZATION();
    DECLARE_SCRIPTING_TYPE(AudioMicPlayback);
private:
    Array<byte> _buffer;
    AudioDataInfo _format;
    bool _recording;

public:
    void OnStart() override;
    void OnDestroy() override;
    void OnUpdate() override;

private:
    void OnButtonClicked();
    void OnInputRead(AudioDataInfo format, Span<byte> samples);
};

// .cpp
#include "Engine/Core/Log.h"
#include "Engine/Input/Input.h"
#include "Engine/Audio/Audio.h"
#include "Engine/Level/Level.h"

AudioMicPlayback::AudioMicPlayback(const SpawnParams& params)
    : Script(params)
{
_   tickUpdate = true;
}

void AudioMicPlayback::OnStart()
{
    _buffer.Clear();
    _format = AudioDataInfo();
}

void AudioMicPlayback::OnDestroy()
{
    // Cleanup
    _buffer.Clear();
    if (_recording)
    {
        _recording = false;
        Audio::InputRead.Unbind<AudioMicPlayback, &AudioMicPlayback::OnInputRead>(this);
        Audio::CloseInput();
    }
}

void AudioMicPlayback::OnUpdate()
{
    // Toggle recording/playback via `G` key
    if (Input::GetKeyDown(KeyboardKeys::G))
    {
        OnButtonClicked();
    }
}

void AudioMicPlayback::OnButtonClicked()
{
    // Toggle recording
    if (_recording)
    {
        LOG(Info, "Stop recording");
        Audio::InputRead.Unbind<AudioMicPlayback, &AudioMicPlayback::OnInputRead>(this);
        Audio::CloseInput();
    }
    else
    {
        LOG(Info, "Start recording");
        if (Audio::OpenInput())
        {
            LOG(Error, "Failed to open audio input");
            return;
        }
        _buffer.Clear();
        Audio::InputRead.Bind<AudioMicPlayback, &AudioMicPlayback::OnInputRead>(this);
    }
    _recording = !_recording;

    // If we have recorded data, create an audio clip and play it
    if (!_recording && _buffer.Count() > 0)
    {
        LOG(Info, "Playing recorded audio ({}s, {} samples, {} Hz)", _format.GetLength(), _buffer.Count(), _format.SampleRate);
        auto clip = Content::CreateVirtualAsset<AudioClip>();
        clip->Init(_format, ToSpan(_buffer));
        auto source = New<AudioSource>();
        source->SetName(StringView(TEXT("Mic Playback")));
        source->SetPlayOnStart(true);
        source->SetIsLooping(false);
        source->Clip = clip;
        Level::SpawnActor(source);
        source->DeleteObject(_format.GetLength());
        _format = AudioDataInfo();
        _buffer.Clear();
    }
}

void AudioMicPlayback::OnInputRead(AudioDataInfo format, Span<byte> samples)
{
    if (!_recording)
        return;
    if (_buffer.Count() == 0)
        _format = format;
    else
        _format.NumSamples += format.NumSamples;
    _buffer.Add(samples.Get(), samples.Length());
}
```
***
