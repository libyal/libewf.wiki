# Python development

## Get version
```
import pyewf

pyewf.get_version()
```

## Open handle
```
import pyewf


ewf_handle = pyewf.handle()

ewf_handle.open(["image.E01"])

ewf_handle.close()
```

**Note that self.ewf_handle.open() requires a list of all the segment filenames 
in a set of EWF files e.g. ["image.E01", "image.E02", ...]. You can use the 
glob to obtain a list of available EWF segment files from e.g. "image.E01".**

To glob the EWF files:
```
filenames = pyewf.glob(filename)
```

And then provide it to self.ewf_handle.open() as:
```
self.ewf_handle.open(filenames)
```

**Note that the explicit call to close is not required.**

## Open handle using a file-like object
```
import pyewf


file_object = open("image.E01", "rb")

ewf_handle = pyewf.handle()

ewf_handle.open_file_objects([file_object])

ewf_handle.close()
```

**Note that the explicit call to close is not required.**

## Combining pyewf with pytsk3
```
import pyewf
import pytsk3


class ewf_Img_Info(pytsk3.Img_Info):
  def __init__(self, ewf_handle):
    self._ewf_handle = ewf_handle
    super(ewf_Img_Info, self).__init__(
        url="", type=pytsk3.TSK_IMG_TYPE_EXTERNAL)

  def close(self):
    self._ewf_handle.close()

  def read(self, offset, size):
    self._ewf_handle.seek(offset)
    return self._ewf_handle.read(size)

  def get_size(self):
    return self._ewf_handle.get_media_size()


ewf_handle = pyewf.handle()

ewf_handle.open(["image.E01"])

img_info = ewf_Img_Info(ewf_handle)

fs_info = pytsk3.FS_Info(img_info, offset=63 * 512)
```

## Also see
```
import pyewf

help(pyewf)
help(pyewf.handle)
```

