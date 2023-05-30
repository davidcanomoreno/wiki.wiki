$roomLists = Get-DistributionGroup -Filter 'RecipientTypeDetails -eq "RoomList"'
$roomLists | Sort-Object DisplayName