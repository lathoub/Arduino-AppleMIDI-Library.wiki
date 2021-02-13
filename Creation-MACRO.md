```cpp
#define APPLEMIDI_CREATE_INSTANCE(Type, Name, SessionName, Port) \
    APPLEMIDI_NAMESPACE::AppleMIDISession<Type> Apple##Name(SessionName, Port); \
    MIDI_NAMESPACE::MidiInterface<
          APPLEMIDI_NAMESPACE::AppleMIDISession<Type>, 
          APPLEMIDI_NAMESPACE::AppleMIDISettings>
       Name((APPLEMIDI_NAMESPACE::AppleMIDISession<Type>&)Apple##Name);
```