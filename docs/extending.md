# Extending

React to every dump in your own code through a PSR-14 event.

## `DumpEvent`

`KonradMichalik\Typo3DumpServer\Event\DumpEvent` is dispatched for every dump sent to the dump server or the file sink. Dumps made before TYPO3's event dispatcher is available are delivered without an event.

| Method | Returns |
| --- | --- |
| `getValue()` | The original dumped value |
| `getType()` | The type of the value, as `gettype()` reports it |
| `getContext()` | The context collected with the dump: filled for the file sink, empty for dumps sent to the dump server |

A listener that logs the type of every dump:

```php
use KonradMichalik\Typo3DumpServer\Event\DumpEvent;
use TYPO3\CMS\Core\Attribute\AsEventListener;

#[AsEventListener]
final class MyDumpEventListener
{
    public function __invoke(DumpEvent $event): void
    {
        $type = $event->getType();

        // $event->getValue() returns the original dumped value, which can contain
        // credentials, session data, or personal data. Log only $type or explicitly
        // redacted metadata, never the raw value.
        error_log("Dumped value of type: {$type}");
    }
}
```

> [!NOTE]
> Register your event listener via the `AsEventListener` attribute (TYPO3 >= 13) or in your service configuration (see [docs](https://docs.typo3.org/m/typo3/reference-coreapi/12.4/en-us/ExtensionArchitecture/HowTo/Events/Index.html#extension-development-event-listener)).
