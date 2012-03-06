Sometimes you need to describe files, for example, if you integrating elFinder with enterprise document management system. This howto will show how to extend elFinder to show file description gotten from external source.

1. Add command for getting/setting description to connector.
`
class elFinderVolumeMyDriver extends elFinderVolumeLocalFileSystem {
  public function desc($target, $newdesc = NULL) {
    $path = $this->decode($target);

      $description = GetYourCoolDescription($target);

      if ($newdesc != NULL) {
        if (($rc = WriteYourCoolDescription($target, $newdesc) == 0) {
          return -1;
        }
      }
      else {
        return $description;
      }
    }
    return $newdesc;

}
`
Replace GetYourCoolDescription($target) and WriteYourCoolDescription($target, $newdesc) with real code for getting/setting description from external source.