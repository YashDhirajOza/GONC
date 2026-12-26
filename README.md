# GONC: read NetCDF files in pure Go

<p align="center"><img src="docs/banner.svg" alt="gonc: NetCDF, byte by byte, in pure Go" width="100%"></p>

Ocean floats, weather models and climate archives all speak NetCDF. Reading it from Go usually means calling a C library, and on Windows that means an evening lost to compilers.

**gonc** reads the bytes itself. No C, no CGO, only the Go standard library.

## A file, dissected

Open a classic NetCDF file in a hex viewer and this is what you meet first:

```text
43 44 46      "CDF"         yes, this is NetCDF
01            version 1     classic format (2 means 64-bit offsets)
00 00 00 00   0             number of records
00 00 00 0A   tag 10        a list of dimensions follows
00 00 00 02   2             there are two of them
00 00 00 05   5             the first name has five letters
64 65 70 74 68 00 00 00     "depth", padded to a multiple of four
00 00 00 48   72            and its length is 72
```

gonc walks that path and hands you Go values:

```go
nc, err := gonc.Open("ocean.nc")
if err != nil {
    log.Fatal(err)
}
defer nc.Close()

for _, d := range nc.Dims {
    fmt.Printf("%s = %d\n", d.Name, d.Length)
}
```

```text
depth = 72
profile = 4
```

## Where it stands

| Part of the file | Status |
|---|---|
| Magic bytes, version, record count | Done |
| Dimensions | Done |
| Variable names, types and attributes | In progress |
| Global attributes | **Next.** Files that have them cannot be opened yet |
| The data itself | Planned |
| NetCDF-4 (HDF5) | Not planned. That is a different mountain |

Most real files have global attributes, so today gonc is a learning project and not a replacement for a full library. The error you will see is `invalid var_list tag: 12`, where 12 is the tag of an attribute list.

## Try it

```bash
git clone https://github.com/YashDhirajOza/GONC.git
cd GONC
# set your file path in main.go
go run .
```

The reader is one file: [`gonc/netcdf.go`](gonc/netcdf.go). Read it next to the [format specification](https://docs.unidata.ucar.edu/netcdf-c/current/file_format_specifications.html), and binary formats stop being scary.

## Want to help?

The next step is small and well defined: read the global attribute list between the dimensions and the variables. `readAttrList` already exists. It needs to be called in the right place, and tested.

Made by [Yash Oza](https://yash-oza.vercel.app). [More projects](https://yash-oza.vercel.app/projects/).
