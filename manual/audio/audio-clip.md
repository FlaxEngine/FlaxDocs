# Audio Clip

![Audio Clip](media/audio-clip.png)

**Audio Clip** is an binary asset that contains an audio data.
It supports dynamic data streaming and decompression.
All imported audio resources are stored using Audio Clips.

## Window

**Audio Clip Window** is the main tool to preview and reimport audio assets. To show it simply double-click on an audio clip in a Content window.

### Properties panel

![Properties](media/audio-clip-properties.jpg)

This panel shows audio clip properties.

- **General** group contains information about audio data format, size and memory usage.
- **Import Settings** group contains audio import options (restored from last import). You can modify them and press **Reimport** button to update the asset from the source audio file

To learn more about audio import options see dedicated [Audio Import Settings](importing.md) page.

### Runtime-generated audio

Audio Clip can be created as a virtual asset and use `Init` method to create or update audio buffer for runtime-generated PCM data playback.

```cs
public class GeneratePCM : Script
{
    private AudioClip _clip;
    private AudioSource _source;

    public float Duration = 1;
    public float Amplitude = 0.8f;

    /// <inheritdoc/>
    public override void OnStart()
    {
        // Generate PCM data
        const int sampleRate = 44100;
        const float frequencyHz = 440.0f;
        float durationSeconds = Math.Clamp(Duration, 0.01f, 10.0f);
        float amplitude = Amplitude;
        int sampleCount = (int)(sampleRate * durationSeconds);
        byte[] pcmData = new byte[sampleCount * 2];
        for (int i = 0; i < sampleCount; i++)
        {
            float sample = amplitude * Mathf.Sin(2.0f * Mathf.Pi * frequencyHz * i / sampleRate);
            short pcmSample = (short)(sample * short.MaxValue);
            int offset = i * 2;

            // Little-endian 16-bit signed PCM
            pcmData[offset] = (byte)(pcmSample & 0xff);
            pcmData[offset + 1] = (byte)((pcmSample >> 8) & 0xff);
        }

        // Create virtual audio clip
        _clip = Content.CreateVirtualAsset<AudioClip>();
        _clip.Init(new AudioDataInfo
        {
            NumSamples = (uint)sampleCount,
            SampleRate = (uint)sampleRate,
            NumChannels = (uint)1,
            BitDepth = 16,
        }, pcmData);

        // Spawn audio source actor to play it
        _source = new AudioSource
        {
            Name = "Generated Audio",
            PlayOnStart = true,
            IsLooping = true,
            Clip = _clip
        };
        Level.SpawnActor(_source);
    }

    /// <inheritdoc/>
    public override void OnDestroy()
    {
        Destroy(ref _source);
        Destroy(ref _clip);
    }
}
```
